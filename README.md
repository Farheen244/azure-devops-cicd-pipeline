# Azure DevOps CI/CD Pipeline

An Azure DevOps pipeline (`azure-pipelines.yml`) that builds a Docker image, pushes it to Azure Container Registry (ACR), and deploys it to an Azure Web App for Containers.

## Pipeline stages
1. **Build** - Builds the Docker image from the `Dockerfile` and pushes it to ACR, tagged with the build ID and `latest`.
2. **Deploy** - Deploys the pushed image to the Azure Web App using a deployment job with a `production` environment.

## Setup
1. In Azure DevOps, create a Docker Registry service connection to your ACR and an Azure Resource Manager service connection to your subscription.
2. Update the variables in `azure-pipelines.yml`: `dockerRegistryServiceConnection`, `containerRegistry`, `azureSubscription` and `webAppName`.
3. Create a new pipeline in Azure DevOps pointing at this repository and the `azure-pipelines.yml` file.
4. Push to the `main` branch (or run the pipeline manually) to trigger a build and deployment.
