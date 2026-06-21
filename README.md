# Azure DevOps CI/CD for Data Engineering

[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D4?style=flat&logo=azuredevops&logoColor=white)](https://dev.azure.com)
[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)](https://databricks.com)
[![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)](https://getdbt.com)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)](https://terraform.io)

## Overview

Production-grade **CI/CD pipelines** for data engineering teams on Azure. Covers three deployment tracks — **Azure Data Factory** (ARM-based), **Databricks Asset Bundles** (DABs), and **dbt Core** — with dev → staging → prod promotion, automated rollback, and environment-parity checks.

Built from real experience deploying 80+ ADF pipelines across dev/staging/prod using OneBranch YAML and Azure DevOps release pipelines.

---

## Repository Structure

```
azure-devops-cicd-data-engineering/
│
├── adf-cicd/
│   ├── azure-pipelines-adf.yml          # ADF CI/CD pipeline definition
│   ├── arm-parameters-dev.json          # ADF ARM parameters — dev
│   ├── arm-parameters-staging.json      # ADF ARM parameters — staging
│   └── arm-parameters-prod.json         # ADF ARM parameters — prod
│
├── databricks-asset-bundles/
│   ├── databricks.yml                   # DAB bundle definition
│   ├── azure-pipelines-dab.yml          # DAB CI/CD pipeline
│   └── resources/
│       ├── jobs.yml                     # Databricks job definitions
│       └── clusters.yml                 # Cluster policies
│
├── dbt-cicd/
│   └── azure-pipelines-dbt.yml          # dbt CI/CD — slim CI + prod deploy
│
└── scripts/
    ├── validate_adf_arm.ps1             # ARM template validation script
    └── rollback_adf.ps1                 # ADF rollback to previous publish
```

---

## Deployment Flow

```
Feature Branch → PR → CI (validate + test) → Merge to main
                                                    │
                                          ┌─────────┼──────────┐
                                          ▼         ▼          ▼
                                         Dev    Staging      Prod
                                       (auto)  (auto)    (manual gate)
```

---

## Key Features

- **ADF CI/CD**: ARM template export from dev, parameterised deploy to staging/prod, automated linked service connection swaps
- **Databricks Asset Bundles**: Git-native DAB deployment across environments with cluster policy overrides
- **dbt slim CI**: Only runs `dbt build` on models changed in the PR (`dbt ls --select state:modified+`)
- **Rollback scripts**: PowerShell to revert ADF to previous publish point
- **Environment parity**: Automated check that staging pipeline counts match prod before promoting
