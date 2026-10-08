![image.png](/.attachments/image-ee04bb2c-af11-46e3-b532-ee121125e04c.png)

> Ayvens
> 2026


[[_TOC_]]
[[_TOSP_]]
 

# 1. Purpose

This document describes the release management process for the Omega platform, including versioning, deployment flow, release documentation requirements, approvals, database migrations, and production readiness activities.
The objective is to ensure that all releases are traceable, validated, documented, and consistently deployed across all environments.


 

# 2. Omega Platform Overview

The Omega platform is composed of the following applications and services:

| Component | Description | Technology |
| --- | --- | --- |
| Omega Dispatcher API | Main integration API receiving information from country back offices | .NET 10 |
| Omega Console API | Backend API consumed by the Omega Console frontend | .NET 10 |
| Omega Console | User-facing web application | Angular 20 |
| Omega Partner API | Integration API responsible for marketplace communication and order synchronization | .NET 10 |
| Azure Functions | Background processing workloads such as image processing, spreadsheet processing and scheduled jobs | Azure Functions (.NET 10) |




# 3. Environment Strategy

Omega is deployed and validated through four environments.

```

 DEV
  ↓
 UAT
  ↓
DEMO
  ↓
PROD

```

## DEV

Internal environment used by the development team for:
*   Development activities
*   Bug fixing
*   Integration testing
*   Internal validation

## UAT

User Acceptance Testing environment used for:
*   Functional validation
*   Business verification
*   Backoffice testing
*   Marketplace testing
Deployment promotion beyond UAT requires stakeholder confirmation when applicable.

## DEMO

Environment equivalent to Production from a functional perspective.
Used for:
*   End-to-end testing
*   Validation with real business scenarios
*   Demonstrations
*   Final flow verification with external systems

## PROD

Production environment serving live business operations.





# 4. Versioning Strategy

Omega uses release-based versioning.

Once a version has been validated in DEV and approved for promotion:
1.  A release version is defined.
2.  A Git tag is created in the Azure DevOps main branch.
3.  The tagged artifact becomes the official release candidate.
4.  The same build artifact is promoted unchanged through UAT, DEMO and PROD.
The version number must be aligned across:
*   Azure DevOps tag
*   Release documentation
*   Application artifacts
*   OpenAPI specifications
*   APIM API version


Example:
```
Version: v2.16.0

Git Tag: v2.16.0

OpenAPI Version: v2.16.0

APIM Version: v2.16.0

Wiki Release Entry: v2.16.0
```


 

# 5. CI/CD Deployment Process

Azure DevOps pipelines are configured to deploy applications through all Omega environments.

```
Main Branch
   ↓
 Build
   ↓
  DEV
   ↓
  UAT
   ↓
 DEMO
   ↓
 PROD
```

Automated Activities
--------------------

The pipeline automatically performs:
*   Build generation
*   Dependency restoration
*   Unit test execution
*   Coverage calculation
*   SBOM generation
*   OWASP dependency scanning
*   SonarQube analysis
*   Artifact packaging
*   Deployment

Approval Gates
--------------

Manual approvals are required before:
*   DEMO deployment
*   PROD deployment


---------------------
 

# 6. Release Process

## Step 1 - Development
--------------------

Changes are developed and validated in DEV.
Activities include:
*   Development
*   Unit testing
*   Integration testing
*   Internal verification
*   OpenAPI updates when required

* * *

## Step 2 - Release Preparation
----------------------------

Before deploying to UAT, the following checks must be completed:

### Quality Validation

*   Successful build
*   Unit tests passing
*   Minimum coverage achieved
*   SonarQube quality gate passing
*   OWASP dependency scan completed
*   SBOM generated

### API Validation

If any endpoint or contract has changed:
*   OpenAPI specification updated
*   OpenAPI specification committed to source control
*   APIM deployment files updated

### Database Validation

If database changes are required:
*   Migration script prepared
*   Migration reviewed
*   Rollback approach defined

* * *

## Step 3 - Version Tagging
------------------------

Once DEV validation is completed:
1.  A version number is assigned.
2.  A Git tag is created in Azure DevOps on the main branch.
3.  The release Wiki entry is created.
4.  The tagged artifact becomes the deployment candidate.
This guarantees that the exact same artifact is deployed to all subsequent environments.

* * *

## Step 4 - UAT Deployment
-----------------------

The tagged version is deployed to UAT.
Validation may be performed by:
*   Development team
*   Business users
*   Country backoffice users
*   Marketplace stakeholders
Deployment can only be promoted after successful validation.

* * *

## Step 5 - DEMO Deployment
------------------------

After UAT approval, the same release artifact is promoted to DEMO.
Activities include:
*   End-to-end testing
*   Validation with real data
*   Marketplace verification
*   Business flow execution

* * *

## Step 6 - Production Deployment
------------------------------

After DEMO approval, the same artifact is promoted to PROD.
Post-deployment activities include:
*   Smoke testing
*   API verification
*   Functional validation
*   Monitoring review


 

# 7. Database Migration Process


Database migrations are executed manually.
This approach provides additional control over:
*   Long-running scripts
*   Potential locking situations
*   Sensitive data modifications
*   Production database impact

Migration Execution Process
---------------------------

1.  Deploy application artifacts.
2.  Connect through Azure Bastion.
3.  Execute migration scripts manually.
4.  Validate execution results.
5.  Verify application functionality.



 

# 8. API Management Process

All APIs are exposed through Azure API Management (APIM).
Whenever:
*   An endpoint is added
*   An endpoint is removed
*   A contract changes
*   A request model changes
*   A response model changes
The corresponding OpenAPI specification must be updated.
The OpenAPI specification is versioned together with the application source code and deployed automatically through the CI/CD pipeline.
The APIM version must match the release version.


# 9. Release Documentation

Can be found here:
[Releasing new version - Overview](https://dev.azure.com/aldinternational/Omega/_wiki/wikis/Omega.wiki/17281/Releasing-new-version)

Each version is included with the following format:

Version - X.X.X.X 

> Date from -> Date to

## Changes

* Change 1
* Change 2

## Coverage

| Version | dev (coverage) | uat | demo | prod | NOTES |
| --- | --- | --- | --- | --- | --- |
| OmegaAPI |  |  |  |  |  |
| OmegaConsoleAPI |  |  |  |  |  |
| PartnerAPI |  |  |  |  |  |
| Functions |  |  |  |  |  |
| Console |  |  |  |  |  |

In this table the coverage detected in dev and in which env are deployed.
NOTES specifies if migrations and APIM are needed



# 10. Source Control and Release Strategy

 

Omega follows a **GitFlow-based branching strategy** to separate ongoing development, release preparation, and production maintenance activities.
The main branch types used are:
*   **dev**: integration branch for ongoing development.
*   **feature/***: temporary branches used for new developments.
*   **release/***: temporary branches used to prepare and validate a specific release.
*   **hotfix/***: temporary branches used to resolve production incidents.
*   **main**: production branch containing approved releases.
Official releases are identified using Git tags created on the **main** branch.

 

## Release Process

When a new version is ready for validation:
1.  Development is completed and merged into the **dev** branch.
2.  A **release branch** is created from **dev** using the target version number.

 

*   The release branch is deployed and validated in UAT.
*   Any defects identified during validation are fixed directly in the release branch.
*   Once validation is completed and approved, the release branch is merged into **main**.
*   A Git tag with the release version is created in **main**.
*   The tagged version is promoted to DEMO and PROD.

```
dev
 ↓
release/2.0.12.0
 ↓
UAT Validation
 ↓
main
 ↓
Tag 2.0.12.0
 ↓
DEMO
 ↓
PROD
```

 

## Hotfix Process

When an issue affecting Production is detected:
1.  A **hotfix branch** is created from the currently released Production version.
2.  The required correction is implemented and validated.
3.  The hotfix is deployed to UAT for verification.
4.  Once approved, the hotfix is merged into **main**.
5.  A new Git tag is created.
6.  The corrected version is deployed to DEMO and PROD.
7.  The hotfix is merged into any active release branch and into **dev** to ensure the correction is included in future releases.

```

Tag 2.0.11.0
 ↓
hotfix_2.0.11.1
 ↓
UAT Validation
 ↓
Main
 ↓
Tag 2.0.11.1
 ↓
DEMO
 ↓
PROD
```