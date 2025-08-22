# Prompt for app-livenessProbe.yaml

**Prompt:** Extend the Deployment to include an HTTP livenessProbe on `/` at port 80 with sensible timings (initialDelay 10s, period 10s, timeout 2s, failureThreshold 3).

**Description:** Shows how to add a liveness probe for self-healing.

**Example:** yaml/app-livenessProbe.yaml
