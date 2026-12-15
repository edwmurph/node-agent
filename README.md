# node-agent

A small Kubernetes node temperature exporter. It reads a Linux thermal sensor and exposes the value for a metrics collector to scrape.

## How it works

The Node.js service reads `/sys/class/thermal/thermal_zone0/temp` on each request, converts the value from millidegrees Celsius, and serves a single plain-text metric on port 80 at `/metrics` and `/metrics/`:

```text
node_temp_celcius 42.5
```

The spelling `celcius` is retained for compatibility with existing dashboards. `NODE_NAME` appears in the startup log, not in the metric. The sensor path is fixed, so the runtime must expose a compatible thermal zone at that path. A missing or unreadable sensor prevents a successful temperature read.

Run an instance on each suitable node, for example as a DaemonSet, and configure your collector to scrape the endpoint. Deployment and sensor exposure depend on your cluster and are not provided by this repository.

## Quick start and verification

Build and test the image with Docker:

```sh
docker build -t node-agent:verify .
docker run --rm --network none -v "$PWD/test:/app/test:ro" node-agent:verify node --test test/*.test.js
```

The test starts the real entrypoint with a thermal fixture. It checks the sensor command, conversion, metric name, content type, both scrape paths, unknown routes and startup configuration. It publishes no host ports and does not read a real sensor.

## Image and dependency checks

The multi-stage image uses a pinned official Node 24 Alpine base and locked production dependencies. The runtime starts Node directly and excludes npm, Corepack and Yarn. Audit the dependency stage separately:

```sh
docker build --target dependencies -t node-agent:dependencies .
docker run --rm node-agent:dependencies npm audit --omit=dev
```

CI also audits the lockfile extracted from the actual runtime image in a separate tooling container.

## Release

Push changes to `main`. The workflow verifies actual runtime and package versions, metrics compatibility and current production and OS advisories on native AMD64 and ARM64 runners. High or critical scanner findings block publication, including findings without an available fix. After verification, push a new `vX.Y.Z` tag matching `package.json`. The tag workflow repeats verification before publishing `ghcr.io/edwmurph/node-agent:X.Y.Z` for both architectures. It leaves `latest` unchanged. Deploy using the published manifest digest, never a mutable tag.

Cluster rollout belongs to the personal repository. Keep old image versions until running consumers and required rollback references are cleared and verified.
