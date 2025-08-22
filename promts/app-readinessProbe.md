# Prompt for app-readinessProbe.yaml

**Prompt:** Extend the Deployment to include an HTTP readinessProbe on `/` at port 80 (initialDelay 5s, period 5s, timeout 1s, failureThreshold 3).

**Description:** Demonstrates gating traffic until the app is ready.

**Example:** yaml/app-readinessProbe.yaml
