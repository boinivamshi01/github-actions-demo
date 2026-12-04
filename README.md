# GitHub Actions Docker deployment

The workflow keeps the existing GitHub Pages deployment and also builds and
pushes the site as a Docker image to Docker Hub.

## Configure Docker Hub

Add these repository secrets in **Settings → Secrets and variables → Actions**:

- `DOCKERHUB_USERNAME`: your Docker Hub username
- `DOCKERHUB_TOKEN`: a Docker Hub access token with permission to push images

The image repository is `<DOCKERHUB_USERNAME>/github-actions-demo`.

## Image tags and rollback

Pushes to `main` publish an immutable `sha-<commit>` tag and update `latest`.
Pushing a Git tag such as `v1.2.0` publishes both `v1.2.0` and its commit SHA
tag. Use the immutable version or SHA tag to identify a specific build.

To roll back, open **Actions → Deploy Website → Run workflow**, enter the
existing image tag (for example `sha-<commit>` or `v1.2.0`) in `rollback_tag`,
and run it. The selected image is promoted to `latest`; the original tag stays
available for future rollbacks. This changes the Docker Hub `latest` tag only;
any running service must be configured to pull/restart with the image it needs.
