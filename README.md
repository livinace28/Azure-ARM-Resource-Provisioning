# Azure ARM Resource Provisioning

**Project name:** `Azure_ARM_Resource_Provisioning`\
**Platform:** Microsoft Azure\
**Infrastructure as Code:** Azure Resource Manager (ARM) templates\
**Template format:** JSON\
**Deployment scripting:** PowerShell\
**Initial environment:** Dev\
**Next environment:** Prod

------------------------------------------------------------------------

## 1. Project purpose

This is a continuous, hands-on project to learn and use Azure Resource
Manager (ARM) templates by following the practices used within our
organization.

For each Azure resource, we will:

1.  Create and configure it manually through the Azure Portal in the Dev
    environment.
2.  Understand its settings, dependencies, networking and security
    configuration.
3.  Identify and reuse the relevant ARM templates maintained in the
    organization's `shared` folder.
4.  Supply Dev-specific values through the appropriate JSON parameter
    file in `main`.
5.  Deploy using the organization's PowerShell deployment script.
6.  Validate that the ARM deployment created the expected resources and
    configuration.

We will complete and validate one resource before moving to the next.
After the Dev implementation is established, we will repeat the process
for Prod. Over time, we will add more Azure services while continuing to
use reusable shared templates.

## 2. Core working principle

**Portal first → Understand → ARM templates → Deploy → Validate → Next
resource**

The two implementation stages apply to every resource:

### Stage 1 --- Azure Portal

-   Create the resource manually in Dev.
-   Configure the required properties.
-   Identify dependencies and existing infrastructure.
-   Configure Private Endpoint and Private DNS where supported and
    required.
-   Record the resource, networking and DNS values needed for the ARM
    deployment.
-   Verify the resource and its connectivity.

### Stage 2 --- ARM templates

-   Inspect the relevant reusable templates in `shared`.
-   Understand how the templates are structured and referenced.
-   Use the project-specific implementation in `main`.
-   Create or update the resource's environment-specific parameter JSON
    file.
-   Set deployment conditions and values as required.
-   Run `deploy.ps1` with the relevant template and parameter files.
-   Run `validation.ps1`.
-   Compare the deployed result with the intended configuration captured
    during Portal provisioning.

Do not move to the next resource until the current resource's required
validation has passed.

## 3. Repository and folder conventions

The organization uses two main folders:

-   `shared`: reusable ARM template JSON files.
-   `main`: project-specific deployment implementation, parameter files
    and scripts.

The parameter folder inside `main` contains four environment folders:
`dev`, `test`, `prod` and `dr`. Each environment contains separate JSON
parameter files for individual resource deployments.

Illustrative structure (actual filenames and nesting must follow the
existing repository):

``` text
Azure_ARM_Resource_Provisioning/
├── main/
│   ├── parameters/
│   │   ├── dev/
│   │   │   ├── storage-account.json
│   │   │   ├── key-vault.json
│   │   │   └── sql-server-database.json
│   │   ├── test/
│   │   │   └── ...
│   │   ├── prod/
│   │   │   ├── storage-account.json
│   │   │   ├── key-vault.json
│   │   │   └── sql-server-database.json
│   │   └── dr/
│   │       └── ...
│   ├── deploy.ps1
│   └── validation.ps1
└── shared/
    └── templates/
        └── reusable ARM template JSON files
```

This is a conceptual example, not a prescription to create or rename
files. First inspect the actual organizational repository and follow its
conventions.

### `shared` folder

-   Holds reusable ARM template JSON files.
-   Contains common resource deployment logic that can be referenced by
    project implementations.
-   Should be reused wherever appropriate.
-   Must not be modified unnecessarily. Understand the existing template
    and its intended inputs before considering a change.

### `main` folder

-   Holds project-specific deployment implementation.
-   References reusable templates from `shared`.
-   Contains `deploy.ps1` and `validation.ps1` as used by the project.
-   Contains environment-specific parameter files under `parameters`.

### Environment parameter files

Each environment has its own parameter folder:

  Folder   Purpose             Project priority
  -------- ------------------- ---------------------------------
  `dev`    Development         First
  `test`   Testing             Retain organizational structure
  `prod`   Production          After Dev
  `dr`     Disaster Recovery   Retain organizational structure

Within each environment, separate JSON files provide values for
individual resource deployments. For example, `storage-account.json`
contains the values for the Storage Account deployment, while
`sql-server-database.json` contains the values for the SQL Server and
Database deployment.

A parameter file may contain or supply values such as:

-   Resource Group name.
-   Azure region.
-   Virtual Network name.
-   Subnet name.
-   Resource names and resource-specific properties.
-   Private Endpoint settings.
-   Private DNS settings.
-   Deployment condition values.

The shared template defines the deployment logic; the relevant
environment parameter file supplies the values for that environment. For
example, the reusable Storage Account template can be used with the Dev
parameter file and later with the Prod parameter file, using the
appropriate values for each environment.

The precise parameter names, JSON schema and template relationships must
be learned from the actual shared templates and existing project
examples. Do not assume that every template accepts the same parameters.

## 4. Private Endpoint and Private DNS

Private connectivity is a required part of each resource implementation
wherever the Azure service supports and requires it.

This applies to the Storage Account, Key Vault, Azure SQL
Server/Database and future services in scope.

For each applicable service, we will understand and configure:

-   The relevant Virtual Network and subnet.
-   The Private Endpoint and its target resource.
-   The required Private DNS Zone.
-   Private DNS Zone Group association, where applicable.
-   DNS resolution and private connectivity.
-   Dependencies on existing network and DNS infrastructure.

We will determine which network and DNS components already exist and can
be referenced, and which resource-specific components need to be
created. We will not assume that every resource needs a new VNet, subnet
or DNS zone.

## 5. Conditional deployment

The project follows the organizational pattern of using `1` and `0`
values to control whether a resource is deployed through ARM conditions.

  -----------------------------------------------------------------------
  Value                               Intended behaviour
  ----------------------------------- -----------------------------------
  `1`                                 Enable deployment of the
                                      corresponding resource when its ARM
                                      condition is satisfied.

  `0`                                 Skip deployment of the
                                      corresponding resource.
  -----------------------------------------------------------------------

We will inspect the existing implementation to understand how these
values are declared, passed and evaluated. We will not assume the exact
parameter names or condition syntax before reviewing the shared
templates.

## 6. Azure CLI authentication and subscription context

Authentication and subscription selection are performed manually before
running the deployment or validation scripts.

``` powershell
az login
az account set --subscription "<subscription-id>"
```

The scripts use the existing Azure CLI authentication session and
currently selected subscription.

Project rules:

-   Do not add an unnecessary `az login` operation to `deploy.ps1` or
    `validation.ps1`.
-   Do not automatically switch subscriptions inside the scripts.
-   Verify the active account and subscription context before deployment
    and validation.
-   Use the same intended context for both deployment and validation.

## 7. Deployment script

`main/deploy.ps1` is used to run the ARM deployment.

The existing organizational workflow passes the relevant ARM template
JSON file and environment-specific parameter JSON file to the PowerShell
script.

We will inspect the actual script and follow its established interface.
We will understand:

-   How the template file is selected.
-   How the parameter file is selected.
-   How the deployment scope and Resource Group are supplied.
-   How deployment is invoked.
-   How success and failure are reported.

We will not replace or redesign the script without a clear requirement.

## 8. Validation script

`main/validation.ps1` checks whether the resources deployed through ARM
have the expected configuration.

Validation is more than checking whether the deployment command
succeeded. It must verify the required resource properties and
configuration.

Depending on the resource, checks may include:

-   Resource existence, name, type and Resource Group.
-   Region and resource-specific settings.
-   Network and subnet configuration.
-   Private Endpoint provisioning and connection state.
-   Private DNS Zone and Zone Group associations.
-   Relevant security and access settings.
-   Required dependencies and relationships.

The validation criteria should be based on the intended configuration
captured during the Portal stage and the requirements of the resource.

A resource is complete only after the required validation checks pass.

## 9. Resource roadmap

We will work through the initial resources in this order:

  -----------------------------------------------------------------------
  Sequence                Resource                Work to complete
  ----------------------- ----------------------- -----------------------
  1                       Storage Account         Portal configuration,
                                                  Private Endpoint and
                                                  Private DNS where
                                                  applicable, ARM
                                                  deployment, validation

  2                       Azure Key Vault         Portal configuration,
                                                  Private Endpoint and
                                                  Private DNS, ARM
                                                  deployment, validation

  3                       Azure SQL Server and    Portal configuration,
                          SQL Database            Private Endpoint and
                                                  Private DNS, ARM
                                                  deployment, validation
  -----------------------------------------------------------------------

SQL Server and SQL Database will be treated as related resources. We
will understand their deployment dependencies and private connectivity
requirements before implementing them.

This is an initial sequence, not a limit on project scope. Additional
Azure services will be added as our work and learning progress.

## 10. Environment rollout

### Dev

Dev is the first environment and the reference implementation
environment.

For each resource, complete the Portal stage, record its configuration,
implement the ARM deployment, and pass validation.

### Prod

After the Dev implementation is understood and validated, repeat the
process for Prod using:

-   The reusable templates in `shared`.
-   The corresponding parameter JSON file under `main/parameters/prod`.
-   Prod-specific resource, network and DNS values.
-   The established deployment and validation scripts.

We will reuse deployment logic where possible while keeping
environment-specific values separate. Dev values must not be copied into
Prod without checking that they are correct for the Prod environment.

The `test` and `dr` parameter folders remain part of the organizational
structure, even though the immediate focus is Dev followed by Prod.

## 11. Working and learning rules

1.  Work on one resource at a time.
2.  Always complete Portal provisioning before starting the ARM
    implementation for that resource.
3.  Understand the resource and its dependencies before writing or
    changing code.
4.  Inspect existing shared templates and examples before creating
    anything new.
5.  Reuse shared templates wherever appropriate.
6.  Do not modify shared templates unnecessarily.
7.  Keep environment-specific values in the appropriate resource JSON
    file under `main/parameters/<environment>/`.
8.  Include Private Endpoint and Private DNS configuration wherever
    applicable.
9.  Follow the existing `1`/`0` conditional deployment pattern.
10. Use the existing Azure CLI login and subscription context.
11. Follow the existing `deploy.ps1` interface.
12. Run `validation.ps1` and verify the expected configuration.
13. Do not proceed until the current resource is validated.
14. Keep the implementation beginner-friendly: explain ARM JSON,
    parameters, conditions, references, dependencies and PowerShell as
    we encounter them.
15. Avoid unnecessary complexity and avoid introducing a different
    architecture from the organization's established approach.

## 12. Definition of success

The project will build the practical ability to:

-   Create and configure Azure resources through the Portal.
-   Identify the values and dependencies required for automation.
-   Read and understand the organization's reusable ARM templates.
-   Reference shared templates from project-specific implementation.
-   Work with separate JSON parameter files for Dev, Test, Prod and DR.
-   Understand and use ARM conditions for selective deployment.
-   Deploy through the organization's PowerShell scripts using Azure CLI
    authentication.
-   Validate the actual resource configuration after deployment.
-   Reuse the same approach across Dev and Prod.
-   Extend the project to additional Azure services over time.

------------------------------------------------------------------------

## Final objective

Develop practical expertise in Azure ARM template-based resource
provisioning while following the actual folder structure, reusable
shared templates, environment-specific parameter files, Azure CLI
authentication, PowerShell deployment and validation practices used
within our organization.

**This is a continuous project.** We will keep adding Azure resources
over time, one at a time, without losing the agreed methodology:

**Azure Portal → Understand → ARM Templates → Deploy → Validate → Next
Resource.**

### Immediate starting point

**Dev --- Storage Account**

Start by creating the Storage Account through Azure Portal. Understand
and record its configuration, including its applicable Private Endpoint
and Private DNS setup. Only after the Portal implementation is verified
will we inspect the shared ARM templates and implement the ARM
deployment.
