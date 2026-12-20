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
├── secrets/                             # общие секреты (sops, dotenv) — один источник правды
│   ├── postgres-admin.env               # postgres-password (admin)
│   ├── brdysch-db.env                   # password пользователя brdysch
│   └── rustfs.env                       # RUSTFS_ACCESS_KEY / RUSTFS_SECRET_KEY
├── clusters/main/flux-system/           # точка входа: GitRepository + Flux Kustomization'ы
│   ├── gotk-sync.yaml                   # GitRepository (поменяйте url на свой)
│   ├── sources.yaml                     # Kustomization: ./infrastructure/sources
│   ├── controllers.yaml                 # Kustomization: ./infrastructure/controllers
│   ├── configs.yaml                     # Kustomization: ./infrastructure/configs (+ sops)
│   └── apps.yaml                        # Kustomization: ./apps (+ sops)
├── infrastructure/
│   ├── sources/                         # источники чартов: HelmRepository (fluxcd-community,
│   │                                    #   traefik, jetstack, containeroo, rustfs)
│   │                                    #   + OCIRepository postgresql (bitnamicharts)
│   ├── controllers/
│   │   ├── fluxcd/                      # flux2 (self-managed HelmRelease)
│   │   ├── traefik/                     # traefik
│   │   ├── cert-manager/                # cert-manager (+ CRD из чарта)
│   │   └── local-path-provisioner/      # local-path-provisioner (StorageClass local-path)
│   └── configs/
│       ├── cert-manager/                # ClusterIssuer letsencrypt (ACME HTTP-01)
│       ├── postgresql/                  # bitnami/postgresql (OCIRepository), standalone
│       └── rustfs/                      # rustfs/rustfs, standalone
├── apps/
│   └── brdysch/                         # приложение: GitRepository murtll/brdysch + HelmRelease
│       ├── source.yaml                  # GitRepository (чарт в deploy/helm/brdysch)
│       ├── helmrelease.yaml             # HelmRelease
│       └── values.yaml                  # values приложения (БД, S3, ingress)
└── README.md
```

В каждом каталоге с приложением лежит:

- `helmrelease.yaml` — HelmRelease (chart + версия, values из ConfigMap);
- `values.yaml` — values чарта;
- `kustomization.yaml` — генерирует ConfigMap `<app>-values` (с лейблом
  `reconcile.fluxcd.io/watch: Enabled`, чтобы helm-controller сразу реагировал на изменения values);
- `kustomizeconfig.yaml` — `nameReference`, чтобы kustomize подменял имя ConfigMap
  с хэш-суффиксом в `spec.valuesFrom.name`.

Секреты не дублируются: в корне лежит каталог `secrets/` с dotenv-файлами
(`KEY=VALUE`), зашифрованными sops'ом. Все нужные Secret'ы генерируются из них
`secretGenerator.envs` в `kustomization.yaml` соответствующих каталогов:

| Файл в `secrets/`         | Какие Secret'ы из него генерятся                                        |
|---------------------------|-------------------------------------------------------------------------|
| `postgres-admin.env`      | `postgresql-credentials` (ns postgres, ключ `postgres-password`)         |
| `brdysch-db.env`          | `postgresql-credentials` (ns postgres, ключ `password`) + `brdysch-db` (ns brdysch) |
| `rustfs.env`              | `rustfs-credentials` (ns rustfs) + `brdysch-s3` (ns brdysch)             |

Пути относительные (`../../../secrets/...`) работают потому, что kustomize-controller
собирает с `LoadRestrictionsNone` и корнем = весь артефакт репозитория (ограничение —
в пределах репозитория, за его пределы выйти нельзя).

## Версии чартов

| Компонент               | Чарт                               | Версия   |
|-------------------------|------------------------------------|----------|
| Flux CD                 | fluxcd-community/flux2             | 2.20.0   |
| Traefik                 | traefik/traefik                    | 43.3.1   |
| cert-manager            | jetstack/cert-manager              | 1.22.0   |
| local-path-provisioner  | containeroo/local-path-provisioner | 0.0.40   |
| PostgreSQL              | bitnami/postgresql (OCI `registry-1.docker.io/bitnamicharts`) | 18.12.34 |
| RustFS                  | rustfs/rustfs                      | 1.1.0    |
| brdysch                 | murtll/brdysch `deploy/helm/brdysch` (git, ветка main) | 0.1.0 |

## Секреты: sops + age

Секреты лежат зашифрованными в `secrets/*.env` (sops, формат dotenv: шифруется
весь файл), расшифровываются `kustomize-controller`'ом в Kustomization'ах
`infrastructure-configs` и `apps` (`spec.decryption`).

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

Заполнить реальные значения в трёх файлах и зашифровать их на месте:

```bash
$EDITOR secrets/postgres-admin.env      # postgres-password=...
$EDITOR secrets/brdysch-db.env          # password=...
$EDITOR secrets/rustfs.env              # RUSTFS_ACCESS_KEY=... RUSTFS_SECRET_KEY=...

sops --encrypt --in-place secrets/postgres-admin.env
sops --encrypt --in-place secrets/brdysch-db.env
sops --encrypt --in-place secrets/rustfs.env
```

(пути в `.sops.yaml` подобраны под `(^|/)secrets/.*\.env$`, так что `sops -e -i secrets/<file>` подхватит правило сам;
для расшифровки/правок — `sops secrets/<file>` или `sops --decrypt`.)

Как из них получаются Secret'ы — см. таблицу выше. Значение `password` из
`secrets/brdysch-db.env` должно совпадать в обоих местах автоматически, потому что
файл один и тот же; так же один файл `secrets/rustfs.env` даёт ключи и RustFS, и приложению.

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
- **PostgreSQL**: чарт тянется как OCI-артефакт — `OCIRepository` `postgresql` в
  `infrastructure/sources/postgresql.yaml`
  (`oci://registry-1.docker.io/bitnamicharts/postgresql`, тег `18.12.34` равен версии
  чарта), HelmRelease ссылается на него через `chartRef`. Обновление версии — поменять
  `spec.ref.tag` в OCIRepository (при желании — `spec.ref.digest` для полного пина).
  У bitnami публичные нумерованные теги образов больше не публикуются,
  в values стоит `tag: latest` (сейчас это 18.7.0, совпадает с appVersion чарта);
  для воспроизводимости можно закрепить `digest` (указан комментарием в values).
- **local-path-provisioner** хранит данные в `/opt/local-path-provisioner` на нодах;
  путь меняется в `nodePathMap` в его values.
- Обновление версий: меняете `version` в `helmrelease.yaml` и версию чарта в таблице выше;
  Flux применит изменения сам.
- Проверка локально: `kubectl kustomize infrastructure/controllers` (и другие каталоги).
  Для каталогов с `secretGenerator.envs` из `secrets/` нужен флаг, как у kustomize-controller:
  `kubectl kustomize --load-restrictor=LoadRestrictionsNone infrastructure/configs/postgresql`.
