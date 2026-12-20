# brdysch-infra

GitOps-репозиторий для Kubernetes-инфраструктуры на Flux CD v2.
Состав: Flux CD (управляет сам собой), Traefik (ingress), cert-manager (TLS),
local-path-provisioner (storage), PostgreSQL (Bitnami, standalone), RustFS (standalone)
и приложение brdysch
(чарт из github.com/murtll/brdysch, path `deploy/helm/brdysch`).

## Структура

```
.
├── .sops.yaml                           # правила шифрования sops + age
├── clusters/main/flux-system/           # точка входа: GitRepository + Flux Kustomization'ы
│   ├── gotk-sync.yaml                   # GitRepository (поменяйте url на свой)
│   ├── sources.yaml                     # Kustomization: ./infrastructure/sources
│   ├── controllers.yaml                 # Kustomization: ./infrastructure/controllers
│   ├── configs.yaml                     # Kustomization: ./infrastructure/configs (+ sops)
│   └── apps.yaml                        # Kustomization: ./apps (+ sops)
├── infrastructure/
│   ├── sources/                         # HelmRepository (fluxcd-community, traefik,
│   │                                    #   jetstack, containeroo, bitnami, rustfs)
│   ├── controllers/
│   │   ├── fluxcd/                      # flux2 (self-managed HelmRelease)
│   │   ├── traefik/                     # traefik
│   │   ├── cert-manager/                # cert-manager (+ CRD из чарта)
│   │   └── local-path-provisioner/      # local-path-provisioner (StorageClass local-path)
│   └── configs/
│       ├── cert-manager/                # ClusterIssuer letsencrypt (ACME HTTP-01)
│       ├── postgresql/                  # bitnami/postgresql, standalone
│       └── rustfs/                      # rustfs/rustfs, standalone
├── apps/
│   └── brdysch/                         # приложение: GitRepository murtll/brdysch + HelmRelease
│       ├── source.yaml                  # GitRepository (чарт в deploy/helm/brdysch)
│       ├── helmrelease.yaml             # HelmRelease
│       ├── values.yaml                  # values приложения (БД, S3, ingress)
│       └── secret.sops.yaml.example     # brdysch-db + brdysch-s3
└── README.md
```

В каждом каталоге с приложением лежит:

- `helmrelease.yaml` — HelmRelease (chart + версия, values из ConfigMap);
- `values.yaml` — values чарта;
- `kustomization.yaml` — генерирует ConfigMap `<app>-values` (с лейблом
  `reconcile.fluxcd.io/watch: Enabled`, чтобы helm-controller сразу реагировал на изменения values);
- `kustomizeconfig.yaml` — `nameReference`, чтобы kustomize подменял имя ConfigMap
  с хэш-суффиксом в `spec.valuesFrom.name`.

Для postgresql, rustfs и brdysch дополнительно лежат `namespace.yaml` и `secret.sops.yaml.example`.

## Версии чартов

| Компонент               | Чарт                               | Версия   |
|-------------------------|------------------------------------|----------|
| Flux CD                 | fluxcd-community/flux2             | 2.20.0   |
| Traefik                 | traefik/traefik                    | 43.3.1   |
| cert-manager            | jetstack/cert-manager              | 1.22.0   |
| local-path-provisioner  | containeroo/local-path-provisioner | 0.0.40   |
| PostgreSQL              | bitnami/postgresql                 | 18.12.34 |
| RustFS                  | rustfs/rustfs                      | 1.1.0    |
| brdysch                 | murtll/brdysch `deploy/helm/brdysch` (git, ветка main) | 0.1.0 |

## Секреты: sops + age

Секреты в репозитории лежат зашифрованными (`*.sops.yaml`), расшифровываются
`kustomize-controller`'ом (Kustomization `infrastructure-configs`).

### 1. Ключ age и `sops-age` Secret

```bash
age-keygen -o age.agekey                 # приватный ключ — НЕ коммитить
kubectl -n flux-system create secret generic sops-age \
  --from-file=age.agekey=age.agekey
```

(Если `flux-system` ещё не создан — создайте секрет после bootstrap Flux.)

### 2. Конфиг `.sops.yaml`

Впишите public key (`age1...` из вывода `age-keygen`) в `.sops.yaml` вместо плейсхолдера.

### 3. Шифрование секретов

```bash
cd infrastructure/configs/postgresql
cp secret.sops.yaml.example secret.sops.yaml    # заполнить реальные пароли
sops --encrypt --in-place secret.sops.yaml
# раскомментировать `- secret.sops.yaml` в kustomization.yaml

cd ../rustfs
cp secret.sops.yaml.example secret.sops.yaml
sops --encrypt --in-place secret.sops.yaml
# раскомментировать `- secret.sops.yaml` в kustomization.yaml
```

Ключи секретов:

- `postgresql-credentials` (ns `postgres`): `postgres-password` (admin), `password` (пользователь `app`);
- `rustfs-credentials` (ns `rustfs`): `RUSTFS_ACCESS_KEY`, `RUSTFS_SECRET_KEY`;
- `brdysch-db` (ns `brdysch`): `password` — пароль пользователя `brdysch`
  (то же значение, что `password` в `postgresql-credentials`);
- `brdysch-s3` (ns `brdysch`): `RUSTFS_ACCESS_KEY`, `RUSTFS_SECRET_KEY` — те же ключи, что в `rustfs-credentials`.

## Bootstrap (один раз, вручную)

Flux ставится обычным Helm'ом, а дальше Flux-чарт `flux2` в
`infrastructure/controllers/fluxcd` подхватывает релиз (то же имя `flux` в `flux-system`)
и управляет собой сам.

```bash
# 1. URL репозитория
$EDITOR clusters/main/flux-system/gotk-sync.yaml

# 2. (опционально) секреты как в разделе выше

# 3. Установить Flux
helm repo add fluxcd-community https://fluxcd-community.github.io/helm-charts
helm repo update
helm upgrade --install flux fluxcd-community/flux2 \
  --version 2.20.0 \
  --namespace flux-system --create-namespace \
  -f infrastructure/controllers/fluxcd/values.yaml

# 4. Запустить синхронизацию с гитом
kubectl apply -k clusters/main/flux-system
```

Дальше порядок такой:

1. `infrastructure-sources` — HelmRepository'и;
2. `infrastructure-controllers` — local-path-provisioner (StorageClass `local-path`,
   default), Traefik, Flux (self-managed HelmRelease);
3. `infrastructure-configs` — cert-manager ClusterIssuer, PostgreSQL и RustFS;
4. `apps` — brdysch (HelmRelease с чартом из git-репозитория приложения).

Проверка:

```bash
flux get sources all -A          # если flux CLI установлен
kubectl -n flux-system get helmreleases,kustomizations
kubectl -n traefik get pods
kubectl -n postgres get pods,pvc
kubectl -n rustfs get pods,pvc,svc
```

## Замечания

- **Traefik** открыт через `hostPort` 80/443 на поде — для одной VM в k0s этого
  достаточно, MetalLB не нужен. `http` редиректит на `https`, Service остаётся
  `ClusterIP`. RollingUpdate идёт с `maxSurge: 0`, чтобы старый под освобождал
  порт до старта нового. Namespace `traefik` помечен
  `pod-security.kubernetes.io/enforce: privileged`, т.к. `hostPort` запрещён в
  baseline/restricted PSA. Если нод станет несколько — либо `nodeSelector` на
  нужную ноду, либо `service.spec.type: LoadBalancer` + MetalLB.
- **brdysch**: чарт тянется Flux'ом из `github.com/murtll/brdysch` (GitRepository
  `brdysch`, ветка `main`, чарт `./deploy/helm/brdysch`). Образы —
  `ghcr.io/murtll/brdysch-server:main` и `ghcr.io/murtll/brdysch-client:main`
  (публичные; в проде лучше пиновать `sha-<commit>`). БД: сервис
  `postgresql.postgres.svc.cluster.local`, пользователь/база `brdysch`; S3:
  `http://rustfs-svc.rustfs.svc.cluster.local:9000`, бакет `brdysch-uploads`
  создаётся сервером сам. `ingress.host: brdysch.example.com` — заглушка,
  поменяй на реальный домен. TLS включён: ingress получает аннотацию
  `cert-manager.io/cluster-issuer: letsencrypt`, сертификат кладётся в Secret
  `brdysch-tls`; `server.cookieSecure: true`.
- **cert-manager**: ставится из `jetstack/cert-manager` 1.22.0, CRD ставятся из
  шаблонов чарта (`crds.enabled: true`, `crds.keep: true`). ClusterIssuer
  `letsencrypt` (ACME HTTP-01 через ingressClass `traefik`) лежит в
  `infrastructure/configs/cert-manager/clusterissuer.yaml`. **Перед первым
  использованием**: вписать реальный `email` в ClusterIssuer, а домен
  приложения (`ingress.host`) должен указывать на эту VM и быть доступен с
  интернета по 80/443 (traefik держит их через hostPort). Сертификат
  выпустится только для реального домена — на `example.com` ничего не выпустится.
- **RustFS** наружу не выставлен: ингресса нет, только ClusterIP-сервис
  `rustfs-svc` в ns `rustfs` (приложение ходит на
  `http://rustfs-svc.rustfs.svc.cluster.local:9000`). Консоль — через port-forward:
  `kubectl -n rustfs port-forward svc/rustfs-svc 9001:9001`.
- **PostgreSQL**: у bitnami публичные нумерованные теги образов больше не публикуются,
  в values стоит `tag: latest` (сейчас это 18.7.0, совпадает с appVersion чарта);
  для воспроизводимости можно закрепить `digest` (указан комментарием в values).
- **local-path-provisioner** хранит данные в `/opt/local-path-provisioner` на нодах;
  путь меняется в `nodePathMap` в его values.
- Обновление версий: меняете `version` в `helmrelease.yaml` и версию чарта в таблице выше;
  Flux применит изменения сам.
- Проверка локально: `kubectl kustomize infrastructure/controllers` (и другие каталоги).
