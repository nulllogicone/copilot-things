---
applyTo: 'infra/**'
---

# Infrastructure & CI/CD Instructions

## Bicep Authoring Standards

### Naming Conventions
- **Resources**: Use Azure naming convention abbreviations with project-environment suffix
  - Function App: `{projectName}-{environmentName}-{location}-func`
  - App Service Plan: `{projectName}-{environmentName}-{location}-asp`
  - Storage Account: `{projectName}{environmentName}{location}sa` (no hyphens, max 24 chars)
  - Application Insights: `{projectName}-{environmentName}-{location}-appi`
  - Key Vault: `{projectName}-{environmentName}-{location}-kv` (max 24 chars)
- **Variables**: Use camelCase (e.g., `functionAppName`, `storageAccountName`)
- **Parameters**: Use camelCase (e.g., `projectName`, `environmentName`)
- **Modules**: Use descriptive names matching resource type (e.g., `storage.bicep`, `functionApp.bicep`)

### File Organization
```
infra/
├── main.bicep              # Orchestration template (parameters, modules, outputs)
├── main.bicepparam         # Environment-specific parameters
└── modules/                # Reusable resource modules
    ├── storage.bicep
    ├── functionApp.bicep
    ├── appServicePlan.bicep
    ├── appInsights.bicep
    ├── keyVault.bicep
    └── keyVaultRbac.bicep
```

### Module Design Principles
- **One module per logical resource** (or tightly coupled resources like blob containers within storage)
- **Required parameters**: `name`, `location`, `tags`
- **Consistent parameter order**: name → location → tags → resource-specific params
- **Return outputs** that other modules may need (IDs, names, connection strings)
- **Use `@secure()` decorator** for sensitive outputs (connection strings, keys)

### Parameter Best Practices
- Use **default values** for optional parameters (location, tags, environmentName)
- Use **parameter decorators** for validation and metadata:
  ```bicep
  @description('The project name used for naming convention')
  param projectName string
  
  @allowed(['dev', 'staging', 'prod'])
  param environmentName string = 'dev'
  
  @secure()
  param appInsightsConnectionString string
  ```
- Define **common tags** as an object parameter with defaults
- Use `take()` function to enforce length limits on resource names

### Security Requirements
- **Always use SystemAssigned managed identity** for Function Apps
- **Implement RBAC over access keys** (see `keyVaultRbac.bicep` pattern)
- **Enable HTTPS only** (`httpsOnly: true`)
- **Set minimum TLS version** (`minimumTlsVersion: 'TLS1_2'`)
- **Disable public blob access** (`allowBlobPublicAccess: false`)
- **Store secrets in Key Vault**, reference via `@Microsoft.KeyVault()` syntax in app settings
- **Use OIDC/Workload Identity** for GitHub Actions authentication (no stored credentials)

### Resource Configuration Standards

#### Storage Accounts
- Use **Standard_LRS** for dev/test, consider GRS for production
- Set `kind: 'StorageV2'` for modern features
- Create necessary containers as child resources (e.g., `deployments`)
- **Always set** `supportsHttpsTrafficOnly: true`

#### Function Apps
- Use **FlexConsumption** plan (`skuName: 'FC1'`) for cost optimization
- Set `kind: 'functionapp,linux'` for Linux-based functions
- Configure **Application Insights integration** via connection string
- Configure central log analytics workspace reference for diagnostics
- Use **Key Vault references** for sensitive configuration:
  ```bicep
  APIKEY: '@Microsoft.KeyVault(VaultName=${keyVaultName};SecretName=APIKEY)'
  ```
- Set `FUNCTIONS_WORKER_RUNTIME` explicitly (e.g., `dotnet-isolated`)

#### Key Vault
- Enable **diagnostic settings** with Log Analytics workspace
- Use **RBAC roles** (Key Vault Secrets User) instead of access policies
- Set appropriate **soft delete and purge protection** for production

### Deployment Patterns
- **Validate before deploy**: Always run `az deployment group validate` first
- **Use incremental mode** (default) for safer deployments
- **Name deployments** with run number: `infra-deployment-${github.run_number}`
- **Output key resources** for downstream workflows (Function App name, URLs, principal IDs)
- **Separate resource group creation** from template deployment

## CI/CD Workflow Standards

### Workflow Organization
- **Two separate workflows**:
  - `deploy-infrastructure.yml` - Bicep template validation and deployment
  - `deploy-functionapp.yml` - Application code deployment with tests
- **Path-based triggers**:
  - Infrastructure: `paths: ['infra/**']`
  - Application: `paths: ['src/**', '.github/workflows/deploy-functionapp.yml']`
- **Manual trigger** with environment selection via `workflow_dispatch`

### GitHub Actions Best Practices

#### Authentication GitHub
- Use **OIDC/Workload Identity Federation** with `azure/login@v2`:
  ```yaml
  - name: Azure Login
    uses: azure/login@v2
    with:
      client-id: ${{ secrets.AZUREAPPSERVICE_CLIENTID_* }}
      tenant-id: ${{ secrets.AZUREAPPSERVICE_TENANTID_* }}
      subscription-id: ${{ secrets.AZUREAPPSERVICE_SUBSCRIPTIONID_* }}
  ```
- **Never store** service principal credentials or passwords in secrets

#### Required Permissions
```yaml
permissions:
  id-token: write    # For OIDC authentication
  contents: read     # For checking out code
  actions: write     # For workflow management (if needed)
```

#### Authentication Azure DevOps
- Use **Azure DevOps Service Connections** with workload identity federation
- Configure service connection with appropriate permissions (Contributor or custom role)


#### Infrastructure Workflow Pattern
1. **Validate Job**: Run `az deployment group validate` to catch errors early
2. **Deploy Job**: `needs: validate` - Only run if validation passes
3. **Capture Outputs**: Use `az deployment group show` and write to `$GITHUB_STEP_SUMMARY`
4. **Environment Variables**: Define reusable values at workflow level
   ```yaml
   env:
     AZURE_RESOURCE_GROUP: Solution-Name-RG
     AZURE_LOCATION: westeurope
     BICEP_FILE_PATH: infra/main.bicep
   ```

#### Application Workflow Pattern
1. **Build Job**: Compile and run tests, generate coverage reports
2. **Deploy Job**: `needs: build` - Deploy only if tests pass
3. **Test Reporting**: Upload results to GitHub Actions summary
4. **Artifact Management**: Publish build artifacts for deployment

### Deployment Commands
```bash
# Validate Bicep template
az deployment group validate \
  --resource-group $RESOURCE_GROUP \
  --template-file $BICEP_FILE \
  --parameters $PARAM_FILE

# Deploy infrastructure
az deployment group create \
  --resource-group $RESOURCE_GROUP \
  --template-file $BICEP_FILE \
  --parameters $PARAM_FILE \
  --name "infra-deployment-$RUN_NUMBER" \
  --verbose

# Show deployment outputs
az deployment group show \
  --resource-group $RESOURCE_GROUP \
  --name "infra-deployment-$RUN_NUMBER" \
  --query properties.outputs \
  --output yaml
```

## Environment Management

### Parameter Files
- Use **.bicepparam** files for environment-specific values
- **Never commit secrets** to parameter files
- Reference **existing resources** (like Log Analytics workspace) by resource ID
- Document optional parameters with comments

### Configuration Strategy
- **Infrastructure parameters**: projectName, location, environmentName, logAnalyticsWorkspaceId
- **Application secrets**: Store in Key Vault, reference via managed identity
- **Environment-specific settings**: employerExclusionList, API endpoints

### Multi-Environment Support
- Use **single template** with parameter files per environment
- Implement **environment-specific** workflow inputs for manual deployments
- Consider **separate resource groups** per environment or **separate subscriptions** for isolation
- Use **tags** to identify environment, owner, and application

## Troubleshooting & Maintenance

### Common Issues
- **Name conflicts**: Ensure unique names across subscriptions (especially Storage and Key Vault)
- **RBAC delays**: Wait ~5 minutes after role assignment before using Key Vault references
- **Module dependencies**: Ensure proper dependency chain in main.bicep
- **Length limits**: Use `take()` for resources with character limits

### Best Practices
- **Always validate locally** before pushing: `az bicep build --file main.bicep`
- **Review deployment outputs** for correctness before next steps
- **Monitor workflow runs** for warnings and deprecation notices
- **Keep API versions current** in Bicep resource declarations
- **Document breaking changes** in PR descriptions

### Cost Optimization
- Use **FlexConsumption** for Function Apps where applicable
- Set **appropriate retention** periods for logs and diagnostics
- Review **storage tiers** for blob containers
- Implement **auto-shutdown** for non-production environments (if applicable)

## References
- [Azure Naming Conventions](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Bicep Best Practices](https://learn.microsoft.com/azure/azure-resource-manager/bicep/best-practices)
- [OIDC with GitHub Actions](https://learn.microsoft.com/azure/developer/github/connect-from-azure)
- [Function App Flex Consumption Plan](https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan)
