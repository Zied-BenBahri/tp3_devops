# Node.js CI/CD with Jenkins, Docker, and Kubernetes

A small Node.js web app deployed to a local Kubernetes cluster (Minikube) by a **Jenkins CI/CD pipeline**.
The project shows two ways to deploy: **plain Kubernetes YAML** and **Helm**.

## CI/CD pipeline

```text
 GitHub repo
     |
     v
 1. Checkout code                     (Jenkins pulls the main branch)
     |
     v
 2. Build Docker image      docker build
     |
     v
 3. Push image to Docker Hub      docker push
     |
     v
 4. Deploy to Kubernetes              kubectl apply  OR  helm upgrade --install
```

### How it works

| Stage | What Jenkins does |
| --- | --- |
| Checkout | Clones this repository from GitHub. |
| Build image | Builds the Docker image `ziedbenbahri/tp3-devops-hello`. |
| Push image | Logs in to Docker Hub and pushes the image. |
| Deploy | Deploys the app to Kubernetes with `kubectl` or Helm. |

The build and push stages are controlled by a Jenkins parameter called `BUILD_AND_PUSH`:

- **Disabled (default):** Jenkins skips build and push, and deploys the image already in Docker Hub.
- **Enabled:** Jenkins builds a new image, pushes it, then deploys it.

### Pipeline run

![Jenkins pipeline run](docs/images/jenkins-pipeline.png)

In this run, `BUILD_AND_PUSH` was disabled, so the **build and push stages were skipped** and Jenkins deployed the existing image from Docker Hub.

### Two deployment options

| Pipeline file | Deployment method |
| --- | --- |
| `ci/jenkins/pipeline-no-helm.groovy` | Applies the Kubernetes YAML files with `kubectl apply`. |
| `ci/jenkins/pipeline-helm.groovy` | Installs or updates the `mon-app` release with `helm upgrade --install`. |

Helm makes deployments easier to manage: settings live in one `values.yaml` file, and Helm keeps a release history that allows rollbacks.

### Jenkins credentials

Secrets are stored in Jenkins, not in the code:

| Credential ID | Purpose |
| --- | --- |
| `dockerhub-creds` | Docker Hub username and password, used to push the image. |
| `kubeconfig-dev` | Kubeconfig file, used to access the Kubernetes cluster. |

## Result in Kubernetes

After the pipeline runs, Kubernetes has:

- a **Deployment** running **2 replicas** of the app
- a **NodePort Service** exposing the app on port `30080`

![kubectl output](docs/images/kubectl-resources.png)

## Project structure

```text
app/                  Node.js application and test script
infra/docker/         Dockerfile
infra/k8s/base/       Kubernetes Deployment and Service
infra/helm/mon-app/   Helm chart
ci/jenkins/           Jenkins pipelines
```

## Application

A simple HTTP server that responds with `Hello, World!` on port `3000`.

```bash
npm start   # start the app on http://localhost:3000
npm test    # run the test script
```

> The test script is not yet part of the Jenkins pipeline.

## Possible improvements

- Add a test stage to the pipeline before building the image.
- Tag images with the build number instead of only `latest`.
- Trigger the pipeline automatically on every push (GitHub webhook).

## Technologies

Node.js · Docker · Docker Hub · Jenkins · Kubernetes · Minikube · Helm
