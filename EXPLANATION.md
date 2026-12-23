# How this project was built, and why

A step-by-step walkthrough of the decisions behind `k8s-observability-lab`,
in the order the [ROADMAP](ROADMAP.md) built it. The goal is that every file in
this repo can be explained in an interview: what it does, why it exists, and
what the alternative would have been.

## The big picture

[bakery-orders-api](https://github.com/b0tjim/bakery-orders-api) is a FastAPI
app with a PostgreSQL database and a Prometheus `/metrics` endpoint. This repo
answers two questions:

1. *How would that app run on Kubernetes?* A Helm chart.
2. *How would you know it is healthy once it runs?* Prometheus scraping it,
   Grafana graphing it, and alert rules watching it.

Everything runs on **kind** (Kubernetes in Docker), a real Kubernetes cluster
inside a single Docker container. That choice shaped the project:

| Choice | Why |
|---|---|
| kind instead of a cloud cluster | Free, starts in under a minute, and runs inside GitHub Actions |
| Build the image from source | Works even if no image is published on GHCR yet |
| Database inside the chart | Lab is self-contained; one `make install` brings up everything |
| kube-prometheus-stack | The standard community bundle for Prometheus + Grafana on Kubernetes |
| CI deploys for real | A green badge means "it actually ran", not just "the YAML is valid" |

The [Makefile](Makefile) is the front door: every step a person runs locally
is a `make` target, and CI calls the *same* targets. That way the README, your
laptop and CI can't drift apart.

---

## Step 1: Repo skeleton

**What:** README stub, `.gitignore`, `.editorconfig`, MIT `LICENSE`.

**Why:** the `.gitignore` excludes `.cache/` (where the app source is cloned
for image builds), packaged chart tarballs (`*.tgz`), downloaded subcharts,
local kubeconfigs and `.env`. One early commit had to remove a stray archive
that slipped into the chart folder, a reminder to check `git status` before
committing.

## Step 2: kind cluster (`kind/cluster.yaml`, `make cluster-up` / `cluster-down`)

**What:** a one-node cluster named `bakery-lab`, created and deleted with make.

**Why one node:** a laptop or a CI runner has limited RAM. Multi-node kind
clusters are useful for testing scheduling and node failure, which this lab
doesn't need.

**The port mapping (30080 -> localhost:8080):** kind nodes are Docker
containers, so a NodePort isn't reachable from your machine unless Docker
publishes it. The mapping is there for anyone who wants a NodePort, but the
lab ended up using `kubectl port-forward` everywhere because it needs no
Service type change and works the same in CI.

## Step 3: Getting the image into kind (`scripts/load-image.sh`)

**What:** shallow-clones bakery-orders-api into `.cache/`, runs
`docker build`, then `kind load docker-image` to copy the image into the kind
node.

**Why not pull from GHCR?** At the time, no version tag had been published,
and a lab that depends on a registry breaks the moment that registry or tag
is missing. Building from source makes the lab self-sufficient.

**Why `kind load`?** kind nodes have their own container runtime
(containerd), separate from your Docker. An image you built locally is
invisible to the cluster until it is loaded in.

**Knobs:** `APP_SRC=../bakery-orders-api` reuses an existing checkout, and
`APP_REF` picks a branch. These are plain environment variables so the
script stays readable.

## Step 4: Helm chart scaffold (`Chart.yaml`, `values.yaml`, `_helpers.tpl`)

**What:** the chart's metadata, default values, and named templates for
names, labels and the image reference.

**Why Helm instead of plain YAML?** The same manifests need small
differences (local image vs GHCR image, monitoring on or off). Helm lets one
set of templates take values, and it tracks each install as a *release* that
can be upgraded or rolled back.

**Why `_helpers.tpl`?** Every resource needs the same name and labels. Writing
them once as named templates (`bakery-orders-api.fullname`,
`.labels`, `.selectorLabels`) avoids copy-paste typos that would break a
Service's selector. These follow the shape `helm create` generates, so anyone
who knows Helm recognises them.

**Two kinds of labels:**
- *Selector labels* (`app.kubernetes.io/name`, `instance`) never change for a
  release. Deployments and Services match on them, and a Deployment's selector
  can't be edited after creation, so it must stay stable.
- *Common labels* add the chart version and app version. Those change on
  upgrade, so they are kept out of selectors.

**The 63-character `trunc`:** Kubernetes names and label values are capped at
63 characters; truncating avoids a confusing install error with a long
release name.

**Image tag default:** `image.tag` is empty, so the helper falls back to the
chart's `appVersion`. The chart has two version numbers: `version` is the
chart's own, and `appVersion` is the app it deploys. Bumping `appVersion` is
what picks a new image.

**Current limit:** `v0.1.0` of bakery-orders-api hasn't been tagged yet, so
the default GHCR image doesn't exist and installing with the default values
would end in `ImagePullBackOff`. `make install` works because it uses
`values-kind.yaml` and the locally built image.

## Step 5: In-chart PostgreSQL (StatefulSet, Service, Secret)

**What:** a single `postgres:16-alpine` pod with a 1 GiB volume, a Service
so the app can reach it by name, and a Secret with the credentials.

**Why a StatefulSet and not a Deployment?** A StatefulSet gives the pod a
stable identity and its own PersistentVolumeClaim from `volumeClaimTemplates`.
If the pod restarts, it reattaches the same volume, so data survives.

**Why not the Bitnami PostgreSQL subchart?** It is large, has many options to
explain, and its image distribution has changed over time. About 60 lines of
our own YAML is enough for a local lab and fully explainable.

**`PGDATA` set to a subdirectory:** a fresh volume can contain a
`lost+found` folder, and `initdb` refuses to run in a non-empty directory.
Pointing PostgreSQL one level down avoids that.

**The Secret:** it holds the user, password, database name *and* the full
`DATABASE_URL` the app reads, in the same format as the app's
docker-compose file. The password in `values.yaml` is a clearly-labelled
placeholder (`change-me`) for local use; real environments would use a
managed database (see the azure-terraform-platform project).

**Readiness probe with `pg_isready`:** the pod only counts as ready once
PostgreSQL accepts connections.

## Step 6: App Deployment

**What:** the API container, with `DATABASE_URL` read from the Secret, and
CPU/memory requests and a memory limit.

**Why `secretKeyRef`?** The connection string contains the password, so it
doesn't belong in a ConfigMap or in the Deployment spec itself.

**Requests and limits:** *requests* tell the scheduler how much to reserve
(100m CPU, 128Mi). The *memory limit* stops a leak from taking down the node.
There is deliberately no CPU limit: CPU limits cause throttling even when the
node is idle, and a memory limit is the one that protects the node.

**Migrations as an init container:** before the API starts, an init
container using the same image runs `alembic upgrade head`. If PostgreSQL
isn't up yet, the init container fails and Kubernetes retries it, so the API
never starts against an empty database. The trade-off: with several replicas
every pod tries to migrate; a production setup would use a one-off Job or a
Helm hook.

## Step 7: Probes and the Service

**What:** liveness and readiness probes on `/health`, and a ClusterIP Service
on port 8000.

**Liveness vs readiness:**
- *Readiness* answers "should this pod get traffic?" A failing pod is removed
  from the Service, but not restarted.
- *Liveness* answers "is this pod stuck?" A failing pod is restarted. It has
  a 10-second initial delay so a slow start isn't mistaken for a hang.

**Why ClusterIP?** It is the default and is only reachable inside the
cluster. Access from outside goes through `kubectl port-forward`, which avoids
exposing anything.

**Named port `http`:** the probes, the Service's `targetPort` and the
ServiceMonitor all refer to the port by name, so changing the number only
happens in one place.

## Step 8: `helm lint`, `helm template` and `values-kind.yaml`

**What:** `make lint` runs both commands; `values-kind.yaml` overrides the
image to `bakery-orders-api:local` with `pullPolicy: Never`.

**Why `pullPolicy: Never`?** The image only exists inside the kind node. The
chart's default, `IfNotPresent`, would also use the loaded copy. But if you
forgot `make image`, it would look on Docker Hub and fail with a confusing
`ErrImagePull`. `Never` fails with `ErrImageNeverPull`, which says what's wrong.

**Why both lint and template?** `helm lint` checks chart structure;
`helm template` actually renders every file, catching template errors that
lint can miss.

## Step 9: CI job 1, lint and schema validation

**What:** `.github/workflows/ci.yml` installs a pinned Helm and
**kubeconform**, then runs `make lint`, `make validate`, and `jq empty` on the
dashboard JSON.

**Why kubeconform?** Helm happily renders YAML Kubernetes would reject (a
typo like `contianers`, a string where a number belongs). kubeconform checks
each rendered manifest against the official Kubernetes schemas, *without a
cluster*, in seconds. `-strict` also rejects unknown fields.

**Why validate three renders?** Default values, kind values, and a render
with the ServiceMonitor and PrometheusRule turned on, so the optional
templates are also checked. Those two are CRDs with no built-in schema, so
`-ignore-missing-schemas` skips their schema check; the render still proves
the template compiles.

**Pinned versions** (Helm v3.16.4, kubeconform v0.6.7) keep CI reproducible.
**`permissions: contents: read`** gives the workflow token the least access
it needs.

## Step 10: CI job 2, deploy to kind

**What:** a second job (`needs: lint`) creates a kind cluster with
`helm/kind-action`, then runs `make image` and `make install`.

**Why a separate job that depends on lint?** Lint is fast and catches most
mistakes. There is no point spending several minutes building and deploying
if the chart doesn't even render.

**`helm upgrade --install --wait`:** the same command works for the first
install and every later change, and `--wait` blocks until pods are ready.
`kubectl rollout status` then confirms the Deployment specifically.

## Step 11: CI smoke test (`scripts/smoke-test.sh`)

**What:** port-forwards the Service, calls `/health`, creates an order,
lists orders and checks the new one is there.

**Why this test?** "Pods are running" doesn't prove the app works. Creating
and reading back an order proves the whole path: Service -> pod -> app ->
database -> migrations applied.

**Script details worth knowing:**
- `set -euo pipefail` stops on the first failure.
- `trap 'kill $PF_PID' EXIT` always cleans up the background port-forward.
- A short retry loop waits for the port-forward to start answering instead
  of a fixed `sleep`.

## Step 12: Monitoring stack (`make monitoring-up`, `monitoring/values.yaml`)

**What:** installs **kube-prometheus-stack** into a `monitoring` namespace at
a pinned version (`KPS_VERSION` in the Makefile).

**Why kube-prometheus-stack?** One chart gives the Prometheus Operator,
Prometheus, Grafana, node-exporter and kube-state-metrics, already wired
together. It is what most teams use, so the skills transfer.

**Why pin the version?** This chart releases often and occasionally changes
defaults. Pinning means today's working lab still works next month.

**The values file, line by line:**
- `serviceMonitorSelectorNilUsesHelmValues: false` (and the rule/pod
  equivalents): by default Prometheus only picks up ServiceMonitors labelled
  with *its own* release name. Our app is a separate Helm release, so this
  tells Prometheus to pick up all of them. This is the single most common
  "why isn't my target showing up" problem.
- `retention: 2d` and small requests: it is a lab, not long-term storage.
- `alertmanager.enabled: false`: nothing to send alerts to locally. Alerts
  still show as firing in Prometheus' Alerts page.
- etcd, controller-manager, scheduler, kube-proxy scraping disabled: in kind
  these only listen on localhost, so they would always show as red "down"
  targets and hide the one target that matters.
- `adminPassword: admin` is a local-only placeholder, commented as such.

## Step 13: ServiceMonitor

**What:** an optional ServiceMonitor (`metrics.serviceMonitor.enabled`) that
tells Prometheus to scrape the app Service's `http` port at `/metrics` every
15 seconds.

**Why a ServiceMonitor instead of editing Prometheus config?** With the
Prometheus Operator, scrape config is a Kubernetes object that lives next to
the app. The team that owns the app ships its own monitoring; nobody edits a
central config file.

**Why off by default?** `ServiceMonitor` is a CRD that only exists after
kube-prometheus-stack is installed. If it were on by default, installing the
chart on a plain cluster would fail. That is why the README and CI install
the chart, then the monitoring stack, then upgrade the chart with the flag on.

## Step 14: Grafana dashboard JSON

**What:** `dashboards/bakery-orders-api.json` with a `job` variable and four
panels, all built on the app's `http_requests_total` counter and
`http_request_duration_seconds` histogram.

| Panel | Query idea | Why it matters |
|---|---|---|
| Request rate | `rate(http_requests_total[5m])` by method and path | Traffic: is anyone using it? |
| Latency p50 / p95 | `histogram_quantile` over duration buckets | Typical vs slow requests |
| Error rate | 5xx / all requests | Is it failing users? |
| Orders created | `increase` of `POST /orders` with status 201 | A business metric, not just a technical one |

**Why these four?** They cover three of the four "golden signals" (traffic,
latency, errors) plus one number a bakery owner actually cares about. The
fourth signal, saturation (how full CPU and memory are), isn't on this
dashboard; kube-prometheus-stack ships its own pod CPU and memory dashboards.

**Why `rate()` on counters?** A counter only goes up (and resets on
restart). `rate()` turns it into per-second values and handles resets.

**Why p95 and not the average?** An average hides the slow requests; p95
says "95% of requests were faster than this."

**`clamp_min(..., 1e-9)`** in the error rate avoids dividing by zero when
there is no traffic.

**`or vector(0)`** in the error rate handles an app that has never failed. The
5xx series doesn't exist until the first 5xx, so without this the panel said
"No data" on a perfectly healthy app. That was a real bug in the first version,
fixed later. The alert doesn't need it: no result simply means it doesn't fire.

## Step 15: Dashboard as a ConfigMap

**What:** a ConfigMap labelled `grafana_dashboard: "1"` that embeds the JSON
with `.Files.Get`.

**Why?** kube-prometheus-stack's Grafana runs a sidecar container that watches
for ConfigMaps with that label and loads them as dashboards. The dashboard is
code: versioned, reviewed, and installed with the app, instead of being
clicked together in the UI and lost when the cluster is deleted.
`searchNamespaces: ALL` in the monitoring values lets the sidecar find it in
the app's namespace.

**Why on by default?** Unlike the ServiceMonitor, it is a plain ConfigMap, so
it is harmless on a cluster without Grafana.

## Step 16: PrometheusRule alerts

**What:** two alerts, behind `metrics.prometheusRule.enabled`:

- **BakeryOrdersApiDown** (critical): `up == 0` *or* `absent(up)` for 2
  minutes. `absent()` matters: if the pod or ServiceMonitor disappears,
  there is no `up` series at all, and `up == 0` alone would never fire.
- **BakeryOrdersApiHigh5xxRate** (warning): more than 5% of requests return
  5xx for 5 minutes.

**Why the `for:` durations?** They stop a single failed scrape or a brief
blip from paging someone.

**The escaped `{{ $value }}`:** Helm and Prometheus both use `{{ }}`. The
annotation wraps Prometheus' template in a Helm string so Helm leaves it alone
and Prometheus fills in the percentage.

## Step 17: CI asserts Prometheus scrapes the app

**What:** CI runs `make monitoring-up`, upgrades the chart with the
ServiceMonitor and rules enabled, then `scripts/check-prometheus-target.sh`
port-forwards Prometheus and polls its HTTP API for
`up{service="bakery-bakery-orders-api"}` until it equals 1 (up to ~200s).

**Why?** It is easy to ship a ServiceMonitor that matches nothing (wrong
label, wrong port name) and never notice. This check proves the full chain:
CRD installed -> Prometheus discovered the ServiceMonitor -> it found the
Service -> it scraped `/metrics` successfully.

**Why poll?** Discovery plus the first 15-second scrape takes a while;
a loop with a clear failure message is more reliable than a fixed sleep.

**`if: failure()` step:** if anything breaks, CI prints pods, pod
descriptions, app logs and monitoring pods, so the failure can be diagnosed
from the log without rerunning.

## Step 18: Traffic generator (`scripts/load.sh`)

**What:** sends N requests (default 300) with a random mix: ~30% order
creates, list and get-by-id reads (some 404 on purpose), health checks, and
an invalid id that returns 422.

**Why a mix?** A dashboard with one flat line teaches nothing. Different
paths and status codes make every panel show something. CI runs a small
version (`REQUESTS=30`) so the script itself is tested.

## Step 19: README

**What:** a Mermaid architecture diagram, what the project demonstrates,
prerequisites, a copy-paste quick start, and how to open Grafana, Prometheus
and the API.

**Why Mermaid?** GitHub renders it directly from text, so the diagram is
versioned with the code and never goes stale as a PNG would.

**Honesty note:** there is no dashboard screenshot, and the README says why:
the lab runs on a throwaway cluster, and the honest way to see it is to run
it.

## Step 20: Badges, polish, and `v0.1.0`

**What:** CI, Helm and license badges, and a table describing the dashboard.

**The tag:** pushing tags was denied from the automation sandbox, so the
roadmap says so and the tag is left to push by hand:

```bash
git tag -a v0.1.0 -m "v0.1.0" && git push origin v0.1.0
```

---

## Things deliberately left out (and what to say if asked)

| Left out | Why | Production answer |
|---|---|---|
| Ingress controller | port-forward is enough locally | ingress-nginx or Gateway API with TLS via cert-manager |
| Managed database | Lab must be self-contained | Disable in-chart PostgreSQL, point `DATABASE_URL` at a managed DB |
| Real secret management | Placeholder password in values | Sealed Secrets / External Secrets (see gitops-argocd-platform) |
| Migrations as a Job/Helm hook | Init container is simpler to explain | A `pre-upgrade` hook Job so migrations run once per release |
| HorizontalPodAutoscaler | One replica on one node | HPA on CPU or request rate |
| Alertmanager routing | Nowhere to send alerts locally | Route critical alerts to PagerDuty/Slack |
| Logs and traces | Metrics were the scope | Loki for logs, OpenTelemetry + Tempo for traces |

## Likely interview questions

**"What happens when you run `make install`?"** Helm renders the templates
with `values-kind.yaml`, creates the Secret, PostgreSQL StatefulSet and
Service, and the app Deployment and Service. The app pod's init container
runs migrations (retrying until PostgreSQL is ready), then the API starts,
and readiness on `/health` lets the Service send it traffic. `--wait` returns
once everything is ready.

**"How does Prometheus find your app?"** The chart's ServiceMonitor selects
the app Service by labels and names the `http` port and `/metrics` path. The
Prometheus Operator turns that into scrape config. Our values file lets
Prometheus pick up ServiceMonitors from any release.

**"A target isn't showing up in Prometheus. How do you debug it?"** Check the
ServiceMonitor exists, its selector matches the Service's labels, the port
*name* matches, and Prometheus' `serviceMonitorSelector` allows it. Then look
at Status -> Targets in the Prometheus UI.

**"Liveness vs readiness?"** Readiness removes a pod from traffic; liveness
restarts it. Getting liveness wrong (too aggressive) causes restart loops
under load.

**"Why kind and not minikube?"** Both work. kind runs as plain Docker
containers, starts quickly and has an official GitHub Action, which made it
easy to run the same cluster in CI.

**"Does CI really deploy it?"** Yes. Every push builds the image, deploys to
kind, creates and reads an order, installs Prometheus and Grafana, and
asserts Prometheus reports the app as `up`.

**"Why did your error panel say 'No data' when nothing was wrong?"** A labelled
Prometheus counter has no series until that label combination first happens. With
no 5xx yet, the top of the fraction was empty, and empty divided by anything is
empty. Adding `or vector(0)` turns "never happened" into 0. "No data" should
mean monitoring is broken, not that things are fine.

**"Can you bill from the 'Orders created' panel?"** No, it's an estimate.
`increase()` needs two samples, so it misses the first order after each restart
(the counter first appears already at 1), and it extrapolates, so it can show
fractions. The orders table in PostgreSQL is the source of truth.

**"The database goes down. What does your lab show?"** `/health` only says the
process is running; it doesn't query PostgreSQL. So the pod stays Ready, `up`
stays 1, and BakeryOrdersApiDown does not fire. Order requests fail with 500s,
so the 5xx alert is the one that catches it, if there is traffic. I'd add a
separate readiness endpoint that checks the database, but keep liveness as it
is: restarting the API can't fix a broken database.

**"With three replicas, does Prometheus scrape all of them?"** Yes. The
ServiceMonitor uses the Service to *find* the pods, then Prometheus scrapes each
pod directly. Going through the Service's load balancing would hit a random pod
each time. The queries use `sum`, so they add up across pods. One gap:
BakeryOrdersApiDown would fire if any single pod is down, so with several
replicas I'd split it into "one down" (warning) and "all down" (critical).

**"You change `postgresql.password` and upgrade. What happens?"** The app
breaks. The Secret changes, but PostgreSQL only reads `POSTGRES_PASSWORD` when it
first creates its data directory, so the database keeps the old password. The
running pods also keep their old environment variables, so nothing fails until
the next restart, which makes it confusing. The fix is to run `ALTER USER` in
PostgreSQL first, then update the Secret and restart the app. In a throwaway
lab, recreating the cluster is simpler.

**"Which parts aren't pinned?"** Helm, kubeconform and the monitoring chart are.
The kind node image isn't, so CI gets whatever `helm/kind-action` defaults to
(Kubernetes 1.35 in the December 2026 runs), while kubeconform checks against
the 1.31 schemas. The real deploy covers the gap, but I'd pin both to the same
version so an upgrade is a choice, not a surprise.
