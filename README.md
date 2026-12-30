# Azure ARM Resource Provisioning

**Project Repository:** `Azure_ARM_Resource_Provisioning`  
**Technology:** Microsoft Azure, ARM Templates (JSON), PowerShell  
**Environments:** Dev → Prod  
**Implementation Methodology:** Azure Portal → ARM → Deployment → Validation

---

## 1. Project Purpose

This is a continuous, hands-on project to learn and implement Azure Resource Manager (ARM) template-based resource provisioning by following the practices used within our organization.

We will first create Azure resources manually through the Azure Portal. Once the resources are configured and verified, we will recreate them using ARM templates.

Our organization maintains reusable ARM templates in a central `shared` folder. Project-specific implementation code resides in the `main` folder.

We will reuse the existing shared templates rather than unnecessarily modifying them.

The project will initially cover Storage Account, Key Vault and Azure SQL resources. Over time, we will expand it to additional Azure services using the same reusable ARM implementation approach.

## 2. Core Project Methodology

Every Azure resource must follow this sequence:

**Phase 1 – Azure Portal**

1. Understand the Azure resource.
2. Create the resource manually.
3. Configure its required properties.
4. Configure networking and security.
5. Create its Private Endpoint.
6. Configure its Private DNS integration.
7. Record resource properties and configuration values.
8. Verify the resource through the Azure Portal.

**Phase 2 – ARM Templates**

1. Identify the relevant reusable templates in `shared`.
2. Understand the existing template implementation.
3. Reference the shared templates from `main`.
4. Create or update project-specific ARM templates.
5. Create environment-specific parameter JSON files.
6. Configure conditional deployment using `1` and `0`.
7. Execute deployment using `deploy.ps1`.
8. Execute validation using `validation.ps1`.
9. Compare the ARM-deployed resources with the Portal reference implementation.

**Completion rule:** Do not move to the next resource until the current resource has successfully passed ARM deployment and configuration validation.

## 3. Mandatory Private Connectivity

Private Endpoint and Private DNS configuration are mandatory parts of every applicable resource implementation.

This applies to:

- Storage Account.
- Azure Key Vault.
- Azure SQL Server and SQL Database.
- All future Azure services that support Private Endpoints.

For each resource, we will understand:

- Virtual Network and subnet association.
- Private Endpoint configuration.
- Private DNS Zone requirements.
- Private DNS Zone Group configuration.
- DNS resolution.
- Private connectivity verification.
- Dependencies and existing networking components.

We will identify which networking components can be reused and which configurations must be created separately for individual services.

## 4. Organizational Folder Structure

Our organization uses two main folders.

```text
Azure_ARM_Resource_Provisioning/
│
├── main/
│   ├── parameters/
│   │   ├── dev.parameters.json
│   │   └── prod.parameters.json
│   │
│   ├── deploy.ps1
│   ├── validation.ps1
│   └── project-specific ARM files
│
└── shared/
    └── templates/
        ├── storage-account/
        ├── key-vault/
        ├── sql-server/
        ├── sql-database/
        ├── private-endpoint/
        └── other reusable templates/
```

*This is an illustrative structure. Actual folders and filenames will follow the organization's existing repository conventions.*

### Shared Folder

- Contains reusable ARM template JSON files.
- Provides common resource provisioning logic.
- Is referenced by project-specific implementation.
- Must not be modified unnecessarily.
- Existing templates must be understood before attempting changes.

### Main Folder

- Contains project-specific ARM implementation.
- References reusable templates from `shared`.
- Contains environment-specific parameter JSON files.
- Contains deployment and validation PowerShell scripts.
- Controls resource deployment through parameters and conditions.

## 5. Conditional Deployment

Our ARM implementations will support conditional resource deployment.

We will use `1` and `0` values to control whether particular resources should be deployed.

| Value | Expected behaviour |
|---|---|
| 1 | Deploy the corresponding resource when its condition is satisfied. |
| 0 | Skip deployment of the corresponding resource. |

We will understand the ARM `condition` property and how parameter values control deployment.

## 6. Parameter Management

Environment-specific parameter JSON files will reside in `main`.

They will contain the values required by the ARM templates.

Examples:

- Resource Group.
- Azure region.
- Resource names.
- Virtual Network.
- Subnet.
- Private Endpoint.
- Private DNS Zone.
- Resource-specific configurations.
- Conditional deployment flags.

We will identify the required values from Azure Portal and pass them into the ARM deployments.

Sensitive values must be handled securely and must not be unnecessarily exposed in source code, parameter files or deployment logs.

## 7. Authentication and Subscription Context

Our organization uses Azure CLI authentication.

Before running the deployment scripts, the user manually authenticates and selects the required subscription.

```powershell
az login
az account set --subscription "<subscription-id>"
```

Important rules:

- The deployment script assumes that Azure CLI authentication is already completed.
- The user has already selected the intended subscription.
- `deploy.ps1` must use the existing Azure CLI authentication context.
- `validation.ps1` must use the same context.
- Scripts must not perform unnecessary login operations.
- Scripts must not automatically switch subscriptions.
- We should verify the active subscription context before deployment and validation.

## 8. Deployment Script

**File:** `deploy.ps1`

The deployment script receives the relevant ARM template JSON files and parameter JSON files.

Expected responsibilities:

1. Use the existing authenticated Azure CLI session.
2. Use the currently selected subscription.
3. Receive the appropriate ARM template file.
4. Receive the corresponding parameter JSON file.
5. Execute the ARM deployment.
6. Display deployment results.
7. Report deployment failures appropriately.

We will understand and follow the organization's existing deployment script rather than unnecessarily replacing its implementation.

## 9. Validation Script

**File:** `validation.ps1`

Validation is mandatory after every ARM deployment.

The objective is to confirm that ARM has created the exact resources with the expected configurations.

Validation must cover applicable properties such as:

- Resource existence.
- Resource names and types.
- Resource Group and location.
- Resource configuration.
- Networking configuration.
- Private Endpoint connections.
- Private DNS associations.
- Security configurations.
- Dependencies and relationships.

We will compare the deployed resources against the reference configurations captured during Azure Portal provisioning.

A successful ARM deployment alone does not mean the resource is complete. Required configuration validation must also pass.

## 10. Resource Implementation Roadmap

We will implement resources one at a time.

| Sequence | Resource | Required implementation |
|---|---|---|
| 1 | Storage Account | Portal → Private Endpoint → Private DNS → ARM → Validation |
| 2 | Azure Key Vault | Portal → Private Endpoint → Private DNS → ARM → Validation |
| 3 | Azure SQL Server | Portal → Private Endpoint → Private DNS → ARM → Validation |
| 4 | Azure SQL Database | Portal configuration → ARM → Validation |

SQL Server and SQL Database will be treated as related resources, with their dependencies and deployment requirements understood.

Private connectivity will be included wherever applicable.

### Future Expansion

After the initial resources, we will continue introducing additional Azure services.

For every new service, we will follow the same process:

1. Create through Azure Portal.
2. Understand its configuration and dependencies.
3. Identify reusable templates in `shared`.
4. Implement through `main`.
5. Configure parameters and conditions.
6. Deploy through PowerShell.
7. Validate the resulting resources.

We will maintain one continuous project instead of creating separate projects for every Azure service.

## 11. Environment Strategy

### Dev Environment

Dev is our initial learning and implementation environment.

For every resource:

1. Create through Azure Portal.
2. Record the configuration.
3. Implement using ARM templates.
4. Deploy through PowerShell.
5. Validate against the expected configuration.

### Prod Environment

After establishing and validating the Dev implementation, we will extend it to Prod.

We will:

- Reuse shared templates.
- Create Prod-specific parameter JSON files.
- Supply Prod-specific resource and networking values.
- Configure deployment conditions.
- Deploy using the same PowerShell workflow.
- Execute validation scripts.
- Verify the expected Prod configurations.

We will avoid unnecessary duplication of ARM implementation between environments.

## 12. Learning Principles

The following rules will remain applicable throughout the project.

1. Portal first, ARM second.
2. Work on one resource at a time.
3. Understand the resource before writing ARM code.
4. Reuse organizational templates from `shared`.
5. Do not modify shared templates unnecessarily.
6. Keep project-specific implementation in `main`.
7. Maintain environment-specific JSON parameter files.
8. Include Private Endpoint and Private DNS for every applicable resource.
9. Use conditional deployment where required.
10. Use the existing Azure CLI authentication context.
11. Follow the organizational PowerShell deployment process.
12. Validate every resource after deployment.
13. Do not proceed until validation succeeds.
14. Reuse existing networking components wherever appropriate.
15. Expand the project progressively as new Azure services are introduced.

## 13. Definition of Success

By the end of this continuous project, we should be able to independently:

- Provision Azure resources through Azure Portal.
- Understand resource properties and dependencies.
- Read and understand organizational ARM templates.
- Reference reusable templates from `shared`.
- Write project-specific implementations in `main`.
- Manage JSON parameter files.
- Implement conditional deployments.
- Execute ARM deployments using PowerShell.
- Work with existing Azure CLI authentication.
- Validate resource configurations after deployment.
- Reuse templates across Dev and Prod.
- Provision additional Azure services using the same methodology.

---

## Final Project Objective

Develop practical expertise in Azure ARM template-based infrastructure provisioning while following the actual folder structure, reusable template conventions, authentication approach, deployment scripts and validation practices used within our organization.

**This is a continuous project, not a fixed set of three or four resources.**

We will keep adding Azure services over time while maintaining the same implementation methodology:

**Azure Portal → Understand → ARM Templates → Deploy → Validate → Next Resource.**
