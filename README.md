# Homelab GitHub Workflows

Centralized repository for reusable GitHub Actions workflows used across homelab projects.

This repo helps keep CI/CD logic in one place so each project can share the same:

- security checks
- build and image validation
- SonarQube analysis
- deployment image publishing flow

## Repository Structure

```text
workflows/
	Hugo_Deploy.yaml
	Hugo_MergeRequest.yaml
```

## Available Workflows

### `Hugo_Deploy.yaml`

Reusable deployment workflow (`workflow_call`) intended for post-merge/release pipelines.

What it does:

1. Checks out source code (including submodules)
2. Builds a local Docker image for scanning
3. Runs Trivy image vulnerability scan (`HIGH,CRITICAL`)
4. Generates the next alpha version tag
5. Builds and pushes multi-architecture Docker image (`amd64`, `arm64`) to Docker Hub
6. Runs SonarQube scan

Inputs:

- `dockerhub_username` (optional, default: `anvaplus`)
- `image_name` (optional, defaults to caller repo name)
- `sonar_organization` (required)

Required secrets:

- `DOCKERHUB_TOKEN`
- `SONAR_TOKEN`

### `Hugo_MergeRequest.yaml`

Reusable merge request / pull request validation workflow (`workflow_call`).

What it does:

1. Checks out source code (including submodules)
2. Runs Gitleaks secret scan
3. Runs Trivy config scan (`HIGH,CRITICAL`)
4. Runs SonarQube scan
5. Builds local Docker image and scans it with Trivy
6. Performs a multi-arch Docker build (`amd64`, `arm64`) without push

Inputs:

- `sonar_organization` (required)

Required secrets:

- `SONAR_TOKEN`

## Usage in a Project

Reference these workflows from another repository using `uses`.

Example (PR validation):

```yaml
name: PR Validation

on:
	pull_request:

jobs:
	validate:
		uses: anvaplus/homelab-github-workflows/workflows/Hugo_MergeRequest.yaml@main
		with:
			sonar_organization: your-sonar-org
		secrets:
			SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Example (deploy):

```yaml
name: Deploy

on:
	push:
		branches: [main]

jobs:
	deploy:
		uses: anvaplus/homelab-github-workflows/workflows/Hugo_Deploy.yaml@main
		with:
			dockerhub_username: anvaplus
			sonar_organization: your-sonar-org
		secrets:
			DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
			SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

## Goal

Provide a single source of truth for homelab CI/CD quality gates and deployment automation.