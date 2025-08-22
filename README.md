# k8s-portfolio

> This repository contains marketing-ready prompts and resulting Kubernetes YAML manifests.


## Prompt Table

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
|---|---|---|---|
| app.yaml | Generate a minimal Kubernetes Deployment and ClusterIP Service for a stateless web app named `demo-app` using image `nginx:1.25`, exposing port 80, with 2 replicas and proper labels/selector. | Base app manifest suitable for marketing demo; demonstrates clean labels/selectors and a simple service. | [yaml/app.yaml](yaml/app.yaml) |
| app-livenessProbe.yaml | Extend the Deployment to include an HTTP livenessProbe on `/` at port 80 with sensible timings (initialDelay 10s, period 10s, timeout 2s, failureThreshold 3). | Shows how to add a liveness probe for self-healing. | [yaml/app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| app-readinessProbe.yaml | Extend the Deployment to include an HTTP readinessProbe on `/` at port 80 (initialDelay 5s, period 5s, timeout 1s, failureThreshold 3). | Demonstrates gating traffic until the app is ready. | [yaml/app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| app-volumeMounts.yaml | Create a Deployment that mounts an `emptyDir` volume named `web-content` into `/usr/share/nginx/html`. Keep it minimal and production-safe defaults. | Example of ephemeral volume mounts for runtime content. | [yaml/app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| app-cronjob.yaml | Create a CronJob that runs every 5 minutes using `curlimages/curl` to fetch `https://example.com`, with OnFailure restart policy and short histories. | Batch automation via CronJob with trimmed histories. | [yaml/app-cronjob.yaml](yaml/app-cronjob.yaml) |
| app-job.yaml | Create a one-off Job that prints a message and exits successfully, using `busybox`. Keep backoffLimit low and restartPolicy Never. | Simple Job primitive for CI-like tasks. | [yaml/app-job.yaml](yaml/app-job.yaml) |
| app-multicontainer.yaml | Create a Deployment with two containers: `nginx` main container and a `busybox` sidecar that tails nginx access logs via a shared `emptyDir` volume. | Sidecar pattern for log processing. | [yaml/app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| app-resources.yaml | Add CPU and memory requests/limits to the web app Deployment: requests 100m/128Mi, limits 300m/256Mi. | Right-sizing resources for predictable scheduling. | [yaml/app-resources.yaml](yaml/app-resources.yaml) |
| app-secret-env.yaml | Create a Secret with keys DB_USER and DB_PASSWORD (stringData), and a Deployment that consumes them via env `valueFrom.secretKeyRef`. | Securely wiring secrets into runtime environment variables. | [yaml/app-secret-env.yaml](yaml/app-secret-env.yaml) |

## References

- Prompt Engineering whitepaper (Google/Kaggle): https://www.kaggle.com/whitepaper-prompt-engineering
- kubectl-ai (Google Cloud Platform): https://github.com/GoogleCloudPlatform/kubectl-ai
