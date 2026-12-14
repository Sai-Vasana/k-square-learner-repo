# Day 1 Task – Docker Image Optimization

**GitHub Repository:** [https://github.com/ayushrajsd/k-square-learner-repo](https://github.com/ayushrajsd/k-square-learner-repo)

### Step 1: Clone the Repository

- Cloned the `main` branch of the provided GitHub repository.
- Navigated to the `claims-app` directory.

### Step 2: Build the Existing Docker Image

Executed the following commands:

```bash
cd claims-app
docker build -t claimdesk:before .
docker images
```

**Initial Docker Image Details:**

| Image      | Disk Usage | Content Size |
| ---------- | ---------: | -----------: |
| claims\:v1 |    1.75 GB |       456 MB |

### Step 3: Optimize the Dockerfile

Reviewed the existing Dockerfile and modified it to reduce image size and improve production readiness.

The following improvements were implemented:

- Used `python:3.12-slim` as the base image.
- Implemented a multi-stage Docker build with separate build and runtime stages.
- Installed dependencies into a separate directory and copied them into the runtime image.
- Copied only the required application files and scripts.
- Created a non-root user (`appuser`) to improve container security.
- Added `EXPOSE 8000` to document the application port.
- Configured a Docker health check to monitor application health.

### Step 4: Build the Optimized Docker Image

Built the updated Docker image using:

```bash
docker build -t optimise:v1 .
docker images
```

**Optimized Docker Image Details:**

| Image                 | Disk Usage | Content Size |
| --------------------- | ---------: | -----------: |
|                       |            |              |
| claims_image\:updated |     252 MB |      60.6 MB |

### Step 5: GitHub Contribution

- Forked the original repository into my GitHub account.
- Updated the Dockerfile with the optimizations.
- Committed and pushed the changes to my forked repository.

### Outcome

Successfully optimized the Docker image from **1.75 GB to 252 MB** in reported disk usage.

This exercise provided hands-on experience with Docker image optimization, multi-stage builds, Docker layer management, container security, and production-oriented Dockerfile practices.
