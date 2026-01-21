---
name: azure-devops-yaml-pipelines
description: Master Azure DevOps YAML-based CI/CD pipelines including multi-stage design, templates, variables, service connections, triggers, and artifact management. Use when building, deploying, or optimizing Azure DevOps pipelines.
---

# Azure DevOps YAML Pipelines

Comprehensive guidance for authoring Azure DevOps YAML-based build and release pipelines with multi-stage design, template management, and production-ready CI/CD patterns.

## When to Use This Skill

- Creating Azure DevOps CI/CD pipelines
- Implementing multi-stage pipeline architectures
- Designing pipeline templates for reusability
- Managing pipeline variables and secrets
- Configuring service connections and environments
- Setting up build triggers and conditions
- Publishing and consuming build artifacts
- Optimizing pipeline performance and reliability

## Core Concepts

### 1. Pipeline Structure

Azure DevOps YAML pipelines consist of:

- **Triggers**: Define when the pipeline runs
- **Stages**: Logical groupings of jobs (e.g., Build, Test, Deploy)
- **Jobs**: Collections of steps that run on an agent
- **Steps**: Individual tasks that execute commands
- **Variables**: Configuration values used throughout the pipeline

### 2. Multi-Stage Pipelines

Multi-stage pipelines organize work into logical phases:

- **Build Stage**: Compile code, run tests, create artifacts
- **Test Stage**: Run integration tests, security scans
- **Deploy Stage**: Deploy to environments (Dev, Staging, Prod)
- **Approval Gates**: Manual or automatic approval between stages

### 3. Templates

Templates enable reusability and consistency:

- **Step Templates**: Reusable sequences of steps
- **Job Templates**: Complete job definitions
- **Stage Templates**: Full stage configurations
- **Variable Templates**: Shared variable definitions

## Quick Start

### Basic Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main
      - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: DotNetCoreCLI@2
  displayName: 'Restore packages'
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  displayName: 'Build solution'
  inputs:
    command: 'build'
    projects: '**/*.sln'
    arguments: '--configuration $(buildConfiguration)'

- task: DotNetCoreCLI@2
  displayName: 'Run tests'
  inputs:
    command: 'test'
    projects: '**/*Tests.csproj'
    arguments: '--configuration $(buildConfiguration) --collect:"XPlat Code Coverage"'
```

## Fundamental Patterns

### Pattern 1: Multi-Stage Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main

variables:
  - group: shared-variables
  - name: buildConfiguration
    value: 'Release'

stages:
- stage: Build
  displayName: 'Build and Test'
  jobs:
  - job: BuildJob
    displayName: 'Build Application'
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: UseDotNet@2
      displayName: 'Use .NET 8.0'
      inputs:
        version: '8.0.x'

    - task: DotNetCoreCLI@2
      displayName: 'Restore NuGet packages'
      inputs:
        command: 'restore'
        projects: '**/*.sln'

    - task: DotNetCoreCLI@2
      displayName: 'Build solution'
      inputs:
        command: 'build'
        projects: '**/*.sln'
        arguments: '--configuration $(buildConfiguration) --no-restore'

    - task: DotNetCoreCLI@2
      displayName: 'Run unit tests'
      inputs:
        command: 'test'
        projects: '**/*Tests.csproj'
        arguments: '--configuration $(buildConfiguration) --no-build --collect:"XPlat Code Coverage"'

    - task: PublishCodeCoverageResults@2
      displayName: 'Publish code coverage'
      inputs:
        summaryFileLocation: '$(Agent.TempDirectory)/**/*.cobertura.xml'

    - task: DotNetCoreCLI@2
      displayName: 'Publish application'
      inputs:
        command: 'publish'
        publishWebProjects: true
        arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'

    - task: PublishBuildArtifacts@1
      displayName: 'Publish artifacts'
      inputs:
        pathToPublish: '$(Build.ArtifactStagingDirectory)'
        artifactName: 'drop'

- stage: Deploy_Dev
  displayName: 'Deploy to Development'
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeployDev
    displayName: 'Deploy to Dev Environment'
    environment: 'development'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            displayName: 'Deploy to Azure App Service'
            inputs:
              azureSubscription: 'Azure-Service-Connection'
              appName: 'myapp-dev'
              package: '$(Pipeline.Workspace)/drop/**/*.zip'

- stage: Deploy_Prod
  displayName: 'Deploy to Production'
  dependsOn: Deploy_Dev
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployProd
    displayName: 'Deploy to Production Environment'
    environment: 'production'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            displayName: 'Deploy to Azure App Service'
            inputs:
              azureSubscription: 'Azure-Service-Connection'
              appName: 'myapp-prod'
              package: '$(Pipeline.Workspace)/drop/**/*.zip'
              deploymentMethod: 'zipDeploy'
```

### Pattern 2: Template-Based Pipeline

**azure-pipelines.yml**:

```yaml
trigger:
  branches:
    include:
      - main
      - feature/*

variables:
  - template: variables/common.yml

stages:
- template: templates/build-stage.yml
  parameters:
    buildConfiguration: 'Release'
    vmImage: 'ubuntu-latest'

- template: templates/deploy-stage.yml
  parameters:
    environment: 'development'
    azureSubscription: 'Azure-Service-Connection'
    appName: 'myapp-dev'
```

**templates/build-stage.yml**:

```yaml
parameters:
- name: buildConfiguration
  type: string
  default: 'Release'
- name: vmImage
  type: string
  default: 'ubuntu-latest'

stages:
- stage: Build
  displayName: 'Build and Test'
  jobs:
  - template: build-job.yml
    parameters:
      buildConfiguration: ${{ parameters.buildConfiguration }}
      vmImage: ${{ parameters.vmImage }}
```

**templates/build-job.yml**:

```yaml
parameters:
- name: buildConfiguration
  type: string
- name: vmImage
  type: string

jobs:
- job: Build
  displayName: 'Build Application'
  pool:
    vmImage: ${{ parameters.vmImage }}
  steps:
  - template: steps/dotnet-build.yml
    parameters:
      buildConfiguration: ${{ parameters.buildConfiguration }}

  - template: steps/dotnet-test.yml
    parameters:
      buildConfiguration: ${{ parameters.buildConfiguration }}

  - template: steps/publish-artifacts.yml
```

**templates/steps/dotnet-build.yml**:

```yaml
parameters:
- name: buildConfiguration
  type: string

steps:
- task: UseDotNet@2
  displayName: 'Use .NET 8.0'
  inputs:
    version: '8.0.x'

- task: DotNetCoreCLI@2
  displayName: 'Restore packages'
  inputs:
    command: 'restore'
    projects: '**/*.sln'

- task: DotNetCoreCLI@2
  displayName: 'Build solution'
  inputs:
    command: 'build'
    projects: '**/*.sln'
    arguments: '--configuration ${{ parameters.buildConfiguration }} --no-restore'
```

### Pattern 3: Variable Management

**variables/common.yml**:

```yaml
variables:
  buildConfiguration: 'Release'
  dotnetVersion: '8.0.x'
  vmImageLinux: 'ubuntu-latest'
  vmImageWindows: 'windows-latest'
```

**Pipeline with variable groups**:

```yaml
variables:
  - group: dev-variables
  - group: shared-secrets
  - name: environment
    value: 'development'

stages:
- stage: Deploy
  variables:
    - group: $(environment)-variables
  jobs:
  - job: DeployJob
    steps:
    - script: echo "Deploying to $(environment)"
    - script: echo "Connection string: $(connectionString)"
```

### Pattern 4: Conditional Execution

```yaml
trigger:
  branches:
    include:
      - main
      - develop
      - release/*

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - script: echo "Building..."

- stage: DeployDev
  condition: eq(variables['Build.SourceBranch'], 'refs/heads/develop')
  dependsOn: Build
  jobs:
  - job: Deploy
    steps:
    - script: echo "Deploying to dev"

- stage: DeployStaging
  condition: startsWith(variables['Build.SourceBranch'], 'refs/heads/release/')
  dependsOn: Build
  jobs:
  - job: Deploy
    steps:
    - script: echo "Deploying to staging"

- stage: DeployProd
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  dependsOn: Build
  jobs:
  - job: Deploy
    steps:
    - script: echo "Deploying to production"
```

### Pattern 5: Artifact Publishing and Consumption

**Publishing artifacts**:

```yaml
steps:
- task: DotNetCoreCLI@2
  displayName: 'Publish application'
  inputs:
    command: 'publish'
    projects: '**/*.csproj'
    arguments: '--configuration Release --output $(Build.ArtifactStagingDirectory)'

- task: PublishBuildArtifacts@1
  displayName: 'Publish build artifacts'
  inputs:
    pathToPublish: '$(Build.ArtifactStagingDirectory)'
    artifactName: 'app-package'
    publishLocation: 'Container'

- task: PublishPipelineArtifact@1
  displayName: 'Publish pipeline artifact'
  inputs:
    targetPath: '$(Build.ArtifactStagingDirectory)'
    artifact: 'compiled-app'
    publishLocation: 'pipeline'
```

**Consuming artifacts**:

```yaml
jobs:
- deployment: DeployApp
  environment: 'production'
  strategy:
    runOnce:
      deploy:
        steps:
        - download: current
          artifact: 'app-package'
          displayName: 'Download build artifacts'

        - task: AzureWebApp@1
          displayName: 'Deploy to App Service'
          inputs:
            package: '$(Pipeline.Workspace)/app-package/**/*.zip'
```

## Advanced Patterns

### Pattern 6: Service Connections

```yaml
# Using Azure service connection
steps:
- task: AzureResourceManagerTemplateDeployment@3
  displayName: 'Deploy ARM Template'
  inputs:
    azureResourceManagerConnection: 'Azure-Service-Connection'
    subscriptionId: '$(azureSubscriptionId)'
    resourceGroupName: 'myapp-rg'
    location: 'East US'
    templateLocation: 'Linked artifact'
    csmFile: 'infrastructure/main.bicep'

# Using Azure CLI
- task: AzureCLI@2
  displayName: 'Run Azure CLI commands'
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az webapp config appsettings set \
        --name myapp \
        --resource-group myapp-rg \
        --settings "Environment=Production"
```

### Pattern 7: Deployment Strategies

**Blue-Green Deployment**:

```yaml
jobs:
- deployment: BlueGreenDeploy
  environment: 'production'
  strategy:
    runOnce:
      deploy:
        steps:
        - task: AzureAppServiceManage@0
          displayName: 'Swap slots'
          inputs:
            azureSubscription: 'Azure-Service-Connection'
            action: 'Swap Slots'
            webAppName: 'myapp-prod'
            resourceGroupName: 'myapp-rg'
            sourceSlot: 'staging'
            swapWithProduction: true
```

**Canary Deployment**:

```yaml
strategy:
  canary:
    increments: [10, 25, 50, 100]
    preDeploy:
      steps:
      - script: echo "Pre-deployment validation"
    deploy:
      steps:
      - task: AzureWebApp@1
        inputs:
          package: '$(Pipeline.Workspace)/drop/**/*.zip'
    routeTraffic:
      steps:
      - script: echo "Routing $(strategy.increment)% traffic"
    postRouteTraffic:
      steps:
      - script: echo "Monitoring canary deployment"
    on:
      failure:
        steps:
        - script: echo "Rolling back canary"
      success:
        steps:
        - script: echo "Canary successful"
```

### Pattern 8: Container Builds

```yaml
stages:
- stage: BuildContainer
  jobs:
  - job: DockerBuild
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: Docker@2
      displayName: 'Build Docker image'
      inputs:
        command: 'build'
        repository: 'myapp'
        dockerfile: 'Dockerfile'
        tags: |
          $(Build.BuildId)
          latest

    - task: Docker@2
      displayName: 'Push to container registry'
      inputs:
        command: 'push'
        containerRegistry: 'MyContainerRegistry'
        repository: 'myapp'
        tags: |
          $(Build.BuildId)
          latest
```

### Pattern 9: Matrix Builds

```yaml
jobs:
- job: TestMultipleVersions
  strategy:
    matrix:
      Net6:
        dotnetVersion: '6.0.x'
      Net7:
        dotnetVersion: '7.0.x'
      Net8:
        dotnetVersion: '8.0.x'
  pool:
    vmImage: 'ubuntu-latest'
  steps:
  - task: UseDotNet@2
    inputs:
      version: $(dotnetVersion)

  - task: DotNetCoreCLI@2
    inputs:
      command: 'test'
      projects: '**/*Tests.csproj'
```

### Pattern 10: Approval and Checks

```yaml
# Configuring environment approvals (done in Azure DevOps UI)
# or using checks in YAML

stages:
- stage: DeployProduction
  jobs:
  - deployment: DeployProd
    environment: 'production'  # Requires approval configured in UI
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to production"

# Manual validation
- task: ManualValidation@0
  timeoutInMinutes: 1440 # 24 hours
  inputs:
    notifyUsers: 'admin@company.com'
    instructions: 'Please validate the deployment before continuing'
```

## Best Practices

### 1. Pipeline Organization

- Use multi-stage pipelines for complex workflows
- Separate build, test, and deployment stages
- Use templates for reusability
- Keep pipeline YAML files modular and maintainable
- Use variable groups for environment-specific settings

### 2. Security

- Store secrets in Azure Key Vault
- Use variable groups for sensitive data
- Never commit secrets to source control
- Use service connections with least privilege
- Enable secret scanning in pipelines
- Use managed identities when possible

### 3. Performance

- Use caching for dependencies
- Enable parallel jobs when possible
- Minimize artifact sizes
- Use self-hosted agents for better performance
- Cache Docker layers
- Use incremental builds

### 4. Reliability

- Implement proper error handling
- Use timeout values appropriately
- Add retry logic for flaky steps
- Monitor pipeline health
- Use deployment gates and approvals
- Implement rollback strategies

### 5. Testing

- Run unit tests in build stage
- Run integration tests in separate stage
- Use test result publishing
- Track code coverage
- Run security scans
- Validate deployments with smoke tests

## Common Tasks

### .NET Application Build

```yaml
steps:
- task: UseDotNet@2
  inputs:
    version: '8.0.x'

- task: DotNetCoreCLI@2
  displayName: 'Restore'
  inputs:
    command: 'restore'

- task: DotNetCoreCLI@2
  displayName: 'Build'
  inputs:
    command: 'build'
    arguments: '--configuration Release --no-restore'

- task: DotNetCoreCLI@2
  displayName: 'Test'
  inputs:
    command: 'test'
    arguments: '--no-build --collect:"XPlat Code Coverage"'

- task: DotNetCoreCLI@2
  displayName: 'Publish'
  inputs:
    command: 'publish'
    publishWebProjects: true
    arguments: '--configuration Release --output $(Build.ArtifactStagingDirectory)'
```

### Azure App Service Deployment

```yaml
- task: AzureWebApp@1
  displayName: 'Deploy Azure App Service'
  inputs:
    azureSubscription: 'Azure-Service-Connection'
    appType: 'webAppLinux'
    appName: 'myapp'
    package: '$(Pipeline.Workspace)/drop/**/*.zip'
    runtimeStack: 'DOTNETCORE|8.0'
```

### NuGet Package Publishing

```yaml
- task: DotNetCoreCLI@2
  displayName: 'Pack NuGet package'
  inputs:
    command: 'pack'
    packagesToPack: '**/*.csproj'
    versioningScheme: 'byBuildNumber'

- task: NuGetCommand@2
  displayName: 'Push to NuGet'
  inputs:
    command: 'push'
    packagesToPush: '$(Build.ArtifactStagingDirectory)/**/*.nupkg'
    nuGetFeedType: 'external'
    publishFeedCredentials: 'NuGet-Service-Connection'
```

## Resources

- **Azure DevOps YAML Schema**: https://aka.ms/yaml
- **Pipeline Task Reference**: https://learn.microsoft.com/azure/devops/pipelines/tasks/
- **Predefined Variables**: https://learn.microsoft.com/azure/devops/pipelines/build/variables
- **Templates**: https://learn.microsoft.com/azure/devops/pipelines/process/templates
- **Deployment Jobs**: https://learn.microsoft.com/azure/devops/pipelines/process/deployment-jobs

## Best Practices Summary

1. **Use multi-stage pipelines** for complex workflows
2. **Leverage templates** for reusability and consistency
3. **Store secrets securely** in Key Vault or variable groups
4. **Implement proper testing** at each stage
5. **Use deployment strategies** like blue-green or canary
6. **Add approval gates** for production deployments
7. **Monitor pipeline performance** and optimize
8. **Use service connections** with least privilege
9. **Version your artifacts** properly
10. **Document pipeline behavior** with display names and comments
