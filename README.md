# MassBank-charts
This repo contains the helm charts to deploy a full MassBank software system into a Kubernetes instance. 

## Installing MassBank from helm repo

The charts are available from our helm repo. You can add them to your helm with:
```
helm repo add massbank https://massbank.github.io/MassBank-charts
```
and update them later with:
```
helm repo update
```

The whole installation is triggered by installing the umbrella chart `massbank`.
To install, we recommend keeping (local) values files with the helm variables and real passwords:
```
helm install massbank massbank/massbank -f msbi-values.yaml -n massbank
```
and later updates can be performed via 
```
helm upgrade massbank massbank/massbank --version v2025.06.2 -f msbi-values.yaml -n massbank
```
Some example values files can be found in the root of this repo.

## Submission portal

The submission portal is available as a standalone chart and as an optional
dependency of the `massbank` umbrella chart. The umbrella value
`massbank-submission-portal.enabled` defaults to `false`; enable it explicitly in
your local values file to install it alongside MassBank. The portal uses one
replica with the `Recreate` deployment strategy because SQLite and uploaded files
are stored on a single-writer runtime volume.

The chart defaults to `ghcr.io/meier-rene/massbank-submission-portal:vm-integration-demo`.
This branch tag is mutable, so the chart uses `image.pullPolicy: Always`; set
`image.tag` in your values to select another tag.

After the chart is published, install it on its own with:

```sh
helm repo update massbank
helm install massbank-submission-portal massbank/massbank-submission-portal \
  --version 0.1.0 -n massbank -f portal-values.yaml
```

For the umbrella chart, add this to the local values file and use the same portal
settings under the `massbank-submission-portal` key:

```yaml
massbank-submission-portal:
  enabled: true
  existingSecret: submission-portal-secrets
```

The standalone chart expects a pre-created Secret containing `github-client-id`,
`github-client-secret`, `session-secret`, and `token-encryption-key`. Set the portal's
host, path prefix, GitHub pull-request target, image, and ingress/TLS values in your
local values file; do not commit credentials.

The runtime PVC stores the SQLite database, uploads, and working files. The chart
retains this PVC when a release is uninstalled, but retention is not a backup. For a
consistent backup, stop the portal before snapshotting or copying the entire runtime
volume. Preserve the Secret (especially `token-encryption-key`) with the backup; restore
the PVC and the same Secret before starting the portal again. Keep one portal replica
and do not share its runtime volume with another release.

## Development Environment

A development container is configured under `.devcontainer/` and provides all necessary tools for Helm chart development (`helm`, plugins `diff` and `unittest`, `kubectl`, `yq`, `kubeconform`, `helm-docs`, and `chart-testing`).

See `.devcontainer/README.md` for instructions on opening the project in the development container and running commands there.

Opening the project in PyCharm does not start the devcontainer automatically. Open `.devcontainer/devcontainer.json` to create or connect to the devcontainer.
