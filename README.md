# brdysch-infra

GitOps repository for the Kubernetes infrastructure on Flux CD v2.
Components: Flux CD (self-managed), Traefik (ingress), cert-manager (TLS),
local-path-provisioner (storage), PostgreSQL (Bitnami, standalone), RustFS (standalone),
Valkey (Socket.IO adapter bus, standalone) and the brdysch application
(chart from github.com/murtll/brdysch, path `deploy/helm/brdysch`).

## Layout

```
.
├── .sops.yaml                           # sops + age encryption rules
├── secrets/                             # shared secrets (sops, dotenv) — single source of truth
│   ├── postgres-admin.env               # postgres-password (admin)
│   ├── brdysch-db.env                   # password of the brdysch user
│   ├── rustfs.env                       # RUSTFS_ACCESS_KEY / RUSTFS_SECRET_KEY
│   ├── brdysch-smtp.env                 # SMTP_USER / SMTP_PASS (SMTP relay for brdysch)
│   ├── brdysch-google.env               # GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET (OAuth)
│   └── valkey.env                       # password (Valkey auth, Socket.IO adapter)
├── clusters/main/flux-system/           # entry point: GitRepository + Flux Kustomizations
│   ├── gotk-sync.yaml                   # GitRepository (point the url at your fork)
│   ├── sources.yaml                     # Kustomization: ./infrastructure/sources
│   ├── controllers.yaml                 # Kustomization: ./infrastructure/controllers
│   ├── configs.yaml                     # Kustomization: ./infrastructure/configs (+ sops)
│   └── apps.yaml                        # Kustomization: ./apps (+ sops)
├── infrastructure/
│   ├── sources/                         # chart sources: HelmRepository (fluxcd-community,
│   │                                    #   traefik, jetstack, containeroo, rustfs, valkey)
│   │                                    #   + OCIRepository postgresql (bitnamicharts)
│   ├── controllers/
│   │   ├── fluxcd/                      # flux2 (self-managed HelmRelease)
│   │   ├── traefik/                     # traefik
│   │   ├── cert-manager/                # cert-manager (+ CRDs from the chart)
│   │   └── local-path-provisioner/      # local-path-provisioner (StorageClass local-path)
│   └── configs/
│       ├── cert-manager/                # ClusterIssuer letsencrypt (ACME HTTP-01)
│       ├── postgresql/                  # bitnami/postgresql (OCIRepository), standalone
│       ├── rustfs/                      # rustfs/rustfs, standalone
│       └── valkey/                      # valkey/valkey (HelmRepository), standalone, auth
├── apps/
│   └── brdysch/                         # application: OCIRepository chart + HelmRelease
│       ├── ocirepository.yaml           # OCIRepository oci://ghcr.io/murtll/charts/brdysch (semver)
│       ├── helmrelease.yaml             # HelmRelease (chartRef -> OCIRepository)
│       └── values.yaml                  # application values (DB, S3, SMTP, Valkey, ingress)
└── README.md
```

Every application directory contains:

- `helmrelease.yaml` — the HelmRelease (chart + version, values come from a ConfigMap);
- `values.yaml` — chart values;
- `kustomization.yaml` — generates the `<app>-values` ConfigMap (labelled
  `reconcile.fluxcd.io/watch: Enabled` so helm-controller reacts to value changes immediately);
- `kustomizeconfig.yaml` — `nameReference` rules so kustomize rewrites the hashed ConfigMap
  name in `spec.valuesFrom.name`.

Secrets are never duplicated: the root `secrets/` directory holds dotenv files
(`KEY=VALUE`) encrypted with sops. All required Secrets are generated from them by
`secretGenerator.envs` in the `kustomization.yaml` of the respective directories:

| File in `secrets/`        | Secrets generated from it                                               |
|---------------------------|-------------------------------------------------------------------------|
| `postgres-admin.env`      | `postgresql-credentials` (ns postgres, key `postgres-password`)          |
| `brdysch-db.env`          | `postgresql-credentials` (ns postgres, key `password`) + `brdysch-db` (ns brdysch) |
| `rustfs.env`              | `rustfs-credentials` (ns rustfs) + `brdysch-s3` (ns brdysch)             |
| `brdysch-smtp.env`        | `brdysch-smtp` (ns brdysch, keys `SMTP_USER`, `SMTP_PASS`)               |
| `brdysch-google.env`      | `brdysch-google` (ns brdysch, keys `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`) |
| `valkey.env`              | `valkey-credentials` (ns valkey, key `password`) + `brdysch-valkey` (ns brdysch, key `password`) |

Relative paths (`../../../secrets/...`) work because kustomize-controller
builds with `LoadRestrictionsNone` and the repository artifact as the root
(the restriction still applies inside the repository — paths cannot escape it).

## Chart versions

| Component               | Chart                              | Version  |
|-------------------------|------------------------------------|----------|
| Flux CD                 | fluxcd-community/flux2             | 2.20.0   |
| Traefik                 | traefik/traefik                    | 43.3.1   |
| cert-manager            | jetstack/cert-manager              | 1.22.0   |
| local-path-provisioner  | containeroo/local-path-provisioner | 0.0.40   |
| PostgreSQL              | bitnami/postgresql (OCI `registry-1.docker.io/bitnamicharts`) | 18.12.34 |
| RustFS                  | rustfs/rustfs                      | 1.1.0    |
| Valkey                  | valkey/valkey (valkey.io/valkey-helm) | 1.1.1 |
| brdysch                 | murtll/brdysch `deploy/helm/brdysch` (git, branch main) | 0.1.0 |

## Secrets: sops + age

Secrets are stored encrypted in `secrets/*.env` (sops, dotenv format: the whole
file is encrypted) and decrypted by `kustomize-controller` in the
`infrastructure-configs` and `apps` Kustomizations (`spec.decryption`).

### 1. age key and the `sops-age` Secret

```bash
age-keygen -o age.agekey                 # private key — do NOT commit
kubectl -n flux-system create secret generic sops-age \
  --from-file=age.agekey=age.agekey
```

(If `flux-system` does not exist yet, create the Secret after bootstrapping Flux.)

### 2. `.sops.yaml` config

Put the public key (`age1...` printed by `age-keygen`) into `.sops.yaml` instead of the placeholder.

### 3. Encrypting secrets

Fill in the real values in the three files and encrypt them in place:

```bash
$EDITOR secrets/postgres-admin.env      # postgres-password=...
$EDITOR secrets/brdysch-db.env          # password=...
$EDITOR secrets/rustfs.env              # RUSTFS_ACCESS_KEY=... RUSTFS_SECRET_KEY=...
$EDITOR secrets/brdysch-smtp.env        # SMTP_USER=... SMTP_PASS=...
$EDITOR secrets/brdysch-google.env      # GOOGLE_CLIENT_ID=... GOOGLE_CLIENT_SECRET=...
$EDITOR secrets/valkey.env              # password=...

sops --encrypt --in-place secrets/postgres-admin.env
sops --encrypt --in-place secrets/brdysch-db.env
sops --encrypt --in-place secrets/rustfs.env
sops --encrypt --in-place secrets/brdysch-smtp.env
sops --encrypt --in-place secrets/brdysch-google.env
sops --encrypt --in-place secrets/valkey.env
```

(The paths in `.sops.yaml` match `(^|/)secrets/.*\.env$`, so `sops -e -i secrets/<file>` picks up the rule automatically;
to decrypt/edit use `sops secrets/<file>` or `sops --decrypt`.)

How these become Secrets — see the table above. The `password` value in
`secrets/brdysch-db.env` stays in sync in both places automatically because
it is one file; likewise the single `secrets/rustfs.env` file feeds both RustFS and the application.
`secrets/brdysch-smtp.env` feeds only `brdysch-smtp` (server `SMTP_USER` / `SMTP_PASS`);
the non-secret SMTP settings (`SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM`) are plain values in `apps/brdysch/values.yaml`.
`secrets/brdysch-google.env` feeds `brdysch-google` (server `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`);
Google OAuth is optional — leave `GOOGLE_CLIENT_ID` empty to hide the "Continue with Google" button.
`secrets/valkey.env` holds the single Valkey password and feeds both `valkey-credentials`
(the Valkey server's `auth.usersExistingSecret`) and `brdysch-valkey` (the server's `REDIS_PASSWORD`);
the non-secret connection URL (`REDIS_URL`) is a plain value in `apps/brdysch/values.yaml`.

## Bootstrap (once, manually)

Flux is installed with plain Helm; after that the `flux2` HelmRelease in
`infrastructure/controllers/fluxcd` adopts the release (same name `flux` in `flux-system`)
and manages Flux itself.

```bash
# 1. Repository URL
$EDITOR clusters/main/flux-system/gotk-sync.yaml

# 2. (optional) secrets as described above

# 3. Install Flux
helm repo add fluxcd-community https://fluxcd-community.github.io/helm-charts
helm repo update
helm upgrade --install flux fluxcd-community/flux2 \
  --version 2.20.0 \
  --namespace flux-system --create-namespace \
  -f infrastructure/controllers/fluxcd/values.yaml

# 4. Start syncing with git
kubectl apply -k clusters/main/flux-system
```

The reconciliation order after that:

1. `infrastructure-sources` — HelmRepositories;
2. `infrastructure-controllers` — local-path-provisioner (default StorageClass `local-path`),
   Traefik, Flux (self-managed HelmRelease);
3. `infrastructure-configs` — cert-manager ClusterIssuer, PostgreSQL, RustFS and Valkey;
4. `apps` — brdysch (HelmRelease with the chart from the application git repository).

Checks:

```bash
flux get sources all -A          # if the flux CLI is installed
kubectl -n flux-system get helmreleases,kustomizations
kubectl -n traefik get pods
kubectl -n postgres get pods,pvc
kubectl -n rustfs get pods,pvc,svc
kubectl -n valkey get pods,pvc,svc
```

## Notes

- **Traefik** is exposed through `hostPort` 80/443 on the pod — enough for a single k0s VM,
  no MetalLB needed. `http` redirects to `https`, the Service stays `ClusterIP`.
  RollingUpdate uses `maxSurge: 0` so the old pod releases the port before the new one starts.
  The `traefik` namespace carries `pod-security.kubernetes.io/enforce: privileged`
  because `hostPort` is forbidden under baseline/restricted PSA. With more nodes, either use a
  `nodeSelector` for the right node or `service.spec.type: LoadBalancer` + MetalLB.
- **brdysch**: the chart is pulled by Flux from `oci://ghcr.io/murtll/charts/brdysch` via the
  `brdysch` OCIRepository (semver range, published on git tags `vX.Y.Z`). Images —
  `ghcr.io/murtll/brdysch-server:X.Y.Z` and `ghcr.io/murtll/brdysch-client:X.Y.Z`
  (public; tag comes from the chart's appVersion). DB: service
  `postgresql.postgres.svc.cluster.local`, user/database `brdysch`; S3:
  `http://rustfs-svc.rustfs.svc.cluster.local:9000`, the `brdysch-uploads` bucket
  is created by the server itself. Email: SMTP relay via `smtp-relay.brevo.com:587`
  (credentials in Secret `brdysch-smtp`; `SMTP_FROM` is a placeholder — set a real sender).
  Google OAuth (optional): Secret `brdysch-google` (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`);
  authorized redirect URI in Google Cloud is `https://<ingress.host>/api/auth/google/callback`. `ingress.host: brdysch.example.com` is a placeholder —
  change it to the real domain. TLS is enabled: the ingress gets the
  `cert-manager.io/cluster-issuer: letsencrypt` annotation, the certificate lands in Secret
  `brdysch-tls`; `server.cookieSecure: true`.
- **Valkey** is the Socket.IO adapter bus for brdysch (pub/sub between server replicas); it is
  cluster-internal only — no ingress, just the ClusterIP service `valkey:6379` in ns `valkey`.
  The chart is the official `valkey/valkey` (HelmRepository `valkey`, url
  `https://valkey.io/valkey-helm`), standalone: a single-replica Deployment (the chart's
  StatefulSet exists only in replication mode), `RollingUpdate`, no persistence — data on an
  `emptyDir`, `save ""` / `appendonly no` — because pub/sub is not durable and the source of
  truth is PostgreSQL. ACL password auth is enabled: the password comes from Secret
  `valkey-credentials` (kustomize-generated from `secrets/valkey.env`). The brdysch server receives
  `REDIS_URL=redis://valkey.valkey.svc.cluster.local:6379` and `REDIS_PASSWORD` (Secret
  `brdysch-valkey`); the app side of the adapter (pattern `redis://:<password>@...` or a separate
  password option) is to be wired in the application. To inspect:
  `kubectl -n valkey exec deploy/valkey -- sh -c 'VALKEYCLI_AUTH="$VALKEY_PROBE_PASSWORD" valkey-cli ping'`.
- **cert-manager**: installed from `jetstack/cert-manager` 1.22.0, CRDs come from the
  chart templates (`crds.enabled: true`, `crds.keep: true`). The ClusterIssuer
  `letsencrypt` (ACME HTTP-01 through ingressClass `traefik`) lives in
  `infrastructure/configs/cert-manager/clusterissuer.yaml`. **Before first use**:
  set a real `email` in the ClusterIssuer, and the application domain
  (`ingress.host`) must point at this VM and be reachable from the internet on
  80/443 (Traefik holds them via hostPort). A certificate can only be issued for a real
  domain — nothing will be issued for `example.com`.
- **RustFS** is not exposed externally: no ingress, only the ClusterIP service
  `rustfs-svc` in ns `rustfs` (the application connects to
  `http://rustfs-svc.rustfs.svc.cluster.local:9000`). Console via port-forward:
  `kubectl -n rustfs port-forward svc/rustfs-svc 9001:9001`.
- **PostgreSQL**: the chart is pulled as an OCI artifact — `OCIRepository` `postgresql` in
  `infrastructure/sources/postgresql.yaml`
  (`oci://registry-1.docker.io/bitnamicharts/postgresql`, tag `18.12.34` equals the chart
  version), and the HelmRelease references it via `chartRef`. To upgrade, change
  `spec.ref.tag` in the OCIRepository (optionally `spec.ref.digest` for a full pin).
  Bitnami no longer publishes numbered public image tags, so values use `tag: latest`
  (currently 18.7.0, matching the chart appVersion);
  for reproducibility, pin `digest` (noted in the values comments).
- **local-path-provisioner** stores data in `/opt/local-path-provisioner` on the nodes;
  the path is configurable in its `nodePathMap` values.
- Upgrading versions: change `version` in `helmrelease.yaml` and the matching chart version
  in the table above; Flux applies the change automatically. Application images update on their
  own, see "Application releases" below.
- Local check: `kubectl kustomize infrastructure/controllers` (and the other directories).
  For directories with `secretGenerator.envs` under `secrets/`, pass the same flag
  kustomize-controller uses:
  `kubectl kustomize --load-restrictor=LoadRestrictionsNone infrastructure/configs/postgresql`.

## Application releases

The brdysch chart is published to GHCR as an OCI artifact by the application's CI on every git tag
`vX.Y.Z`: `oci://ghcr.io/murtll/charts/brdysch` with chart version and appVersion `X.Y.Z` (the
same workflow pushes the images tagged `X.Y.Z`). `apps/brdysch/ocirepository.yaml` points
source-controller at that repository with `ref.semver: ">=0.0.0"`; it rescans every 5 minutes and
picks the highest release tag. When the artifact changes, helm-controller upgrades the HelmRelease
immediately (the 30m `interval` only reconciles drift). No commits to this repository are needed
for an application release.

`apps/brdysch/values.yaml` does not set image tags: the chart templates fall back to its
`appVersion`, which is the release tag.

Releasing a new version: `git tag v0.2.0 && git push origin v0.2.0` in `murtll/brdysch`; the
images and chart are built and pushed, and the cluster upgrades within ~5 minutes.

Until the first `v*` tag is pushed the OCIRepository has no chart to pull and the HelmRelease
reports "artifact not found".
