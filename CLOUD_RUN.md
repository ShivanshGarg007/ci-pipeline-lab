# Cloud Run deployment mapping

This repository currently publishes to Docker Hub and starts the published image with
Docker Compose on a GitHub-hosted runner as an integration/health check. It does
**not** create a persistent production service. A GitHub-hosted runner is temporary
and is discarded after the workflow finishes.

The following is the conceptual mapping for a future Google Cloud Run deployment.
No Google Cloud resources are created and no Cloud Run deployment is performed by
this assignment.

## CI/CD step mapping

| Current Docker Hub / Compose pipeline | Google Cloud equivalent |
| --- | --- |
| `docker/login-action` with `DOCKERHUB_USER` and `DOCKERHUB_TOKEN` | Authenticate to Google Cloud using `google-github-actions/auth`, preferably Workload Identity Federation (WIF). |
| `docker/build-push-action` pushes `<user>/app:<commit-sha>` | Build and push `<region>-docker.pkg.dev/<project-id>/<repository>/app:<commit-sha>` to Artifact Registry. |
| `docker compose pull` and `docker compose up -d` | Deploy that immutable image with `google-github-actions/deploy-cloudrun` or `gcloud run deploy`. |
| `curl http://localhost:8080/health` | Check the deployed Cloud Run service URL at `/health`. |

## Required Google Cloud setup (future work)

1. Create or select a Google Cloud project and enable the Cloud Run and Artifact
   Registry APIs.
2. Create a Docker Artifact Registry repository in the target region.
3. Configure Workload Identity Federation for this GitHub repository and grant the
   federated principal only the permissions it needs.
4. Grant the deployment identity Artifact Registry write access and Cloud Run
   deployment permissions. If it acts as a runtime service account, grant only the
   required service-account user permission.
5. Add non-secret project/repository/region values as GitHub Actions variables and
   the WIF provider and service-account identifiers as GitHub Actions secrets.
6. Replace the Docker Hub login/push steps with Google authentication, Artifact
   Registry authentication, and image publishing. Replace the Compose deployment
   step with a Cloud Run deployment of the exact commit-SHA image.

Prefer Workload Identity Federation over storing a long-lived service-account JSON
key in GitHub. Keep all credentials in GitHub Actions secrets or the identity
provider configuration; never commit tokens, passwords, or service-account keys.

## References

- [Google GitHub Actions authentication](https://github.com/google-github-actions/auth)
- [Deploy to Cloud Run action](https://github.com/google-github-actions/deploy-cloudrun)
- [Deploying container images to Cloud Run](https://cloud.google.com/run/docs/deploying)
- [Artifact Registry documentation](https://cloud.google.com/artifact-registry/docs)
