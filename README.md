# looker
# Looker and BigQuery Security Guides

This repository contains implementation and governance guidance for securing
Looker connections to Google BigQuery, with a focus on keyless authentication,
dynamic data masking, least-privilege permissions, and export controls.

## Repository contents

| Component | Purpose |
|---|---|
| [Looker permission reference](looker_permissions_list.md) | A complete reference of Looker permissions and a recommended “view but no export” permission set. |
| [ADC and service account impersonation setup guide](Looker-BigQuery-ADC-Impersonation-Setup-Guide.html) | An implementation guide for replacing static service-account keys with Application Default Credentials and short-lived impersonation tokens. |
| [BigQuery dynamic data masking runbook](Looker_bigquery_High_Sensitive_runbook.html) | An end-to-end runbook for policy tags, masking policies, IAM grants, Looker/SAML integration, testing, and rollout. |

## Key topics

### Keyless Looker to BigQuery authentication

The [ADC impersonation guide](Looker-BigQuery-ADC-Impersonation-Setup-Guide.html)
covers:

- Looker's Google-managed service agent and Application Default Credentials.
- Granting `roles/iam.serviceAccountTokenCreator` on a use-case service account.
- One-hour impersonation tokens and separation of platform and data identities.
- Looker connection configuration, Terraform examples, and VPC Service Controls.
- A proof-of-concept test plan for INT, migration guidance, and rollback.
- Troubleshooting, security sign-off, acceptance criteria, and a glossary.

Open the guide in a browser or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/Looker-BigQuery-ADC-Impersonation-Setup-Guide.html`.

### Dynamic data masking for highly sensitive data

The [dynamic data masking runbook](Looker_bigquery_High_Sensitive_runbook.html)
covers:

- Data classification taxonomies and policy tags.
- BigQuery Enterprise/Enterprise Plus requirements.
- Masking policies and custom masking routines.
- Attaching tags to existing schemas and at scale.
- IAM precedence for raw and masked readers.
- Looker integration with SAML and per-user OAuth or service-account connections.
- Three-identity testing, Looker export restrictions, operations, rollout, and go-live checks.

Open it locally with:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/Looker_bigquery_High_Sensitive_runbook.html`.

## Recommended reading order

1. Start with the [ADC impersonation guide](Looker-BigQuery-ADC-Impersonation-Setup-Guide.html)
   to understand the proposed authentication model and identity boundaries.
2. Use the [BigQuery dynamic data masking runbook](Looker_bigquery_High_Sensitive_runbook.html)
   when data must remain masked at query time by user or IAM identity.
3. Apply the [Looker permissions reference](looker_permissions_list.md) to limit
   dashboard access and block downloads, scheduling, public Looks, SQL Runner,
   and other data-export paths.

## Core security principles

- Prefer short-lived, impersonated credentials over stored JSON keys.
- Use one BigQuery service account per use case and keep permissions
  data-specific.
- Treat export controls as defense in depth: Looker permissions and BigQuery
  masking address separate risks.
- Follow the principle of least privilege and test positive and negative cases
  before production rollout.
- Avoid `download_without_limit`, public Looks, external scheduling, SQL Runner,
  and unrestricted API credentials for sensitive-data viewer roles.

## Compatibility notes

The HTML guides are self-contained reference documents with responsive styles,
tables of contents, diagrams, and print-friendly layouts. The masking runbook
uses Google Fonts, with system fonts available if network access is unavailable.
