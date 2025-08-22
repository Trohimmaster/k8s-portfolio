# Prompt for app-multicontainer.yaml

**Prompt:** Create a Deployment with two containers: `nginx` main container and a `busybox` sidecar that tails nginx access logs via a shared `emptyDir` volume.

**Description:** Sidecar pattern for log processing.

**Example:** yaml/app-multicontainer.yaml
