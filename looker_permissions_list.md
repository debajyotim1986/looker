# Looker Permissions – Complete Reference

> Note: In Looker, a **Role = Permission Set + Model Set**. The items below are the individual **permissions** you combine into permission sets. Ordered as they appear on the *New Permission Set* page (Admin → Roles).
>
> Source: Google Cloud Looker docs – *Admin settings: Roles* (verified Aug 2026).

## Core Data & Content Viewing

| Permission | Description |
|---|---|
| `access_data` | Base permission to access data from Looker; required for almost every other function. |
| `see_lookml_dashboards` | View LookML (code-defined) dashboards. |
| `see_looks` | View saved Looks in folders. |
| `see_user_dashboards` | View user-defined dashboards in folders. |
| `explore` | Access the Explore page to run ad-hoc queries and build Looks/dashboards. |

## Explore Enhancements

| Permission | Description |
|---|---|
| `create_table_calculations` | View, edit, or add table calculations in Explores. |
| `create_custom_fields` | View, edit, or add custom fields in Explores. |
| `can_create_forecast` | Create and edit forecasts in visualizations. |
| `can_override_vis_config` | Access the Chart Config Editor to customize visualization JSON (Highcharts). |

## Saving Content

| Permission | Description |
|---|---|
| `save_content` | Parent permission enabling saving/editing of content (must pair with save_looks / save_dashboards). |
| `save_dashboards` | Save and edit user-defined dashboards. |
| `save_looks` | Save and edit Looks. |
| `create_public_looks` | Mark a Look as public, generating unauthenticated public URLs. ⚠️ Data exposure risk. |

## Download & Delivery (key for your no-download use case)

| Permission | Description |
|---|---|
| `download_with_limit` | Download Look/dashboard data with a mandatory row limit (≤ 5,000 rows). |
| `download_without_limit` | Download data with no row limit. |
| `schedule_look_emails` | Schedule email deliveries of Looks/dashboards (data leaves as attachments). |
| `schedule_external_look_emails` | Email deliveries to ANY external domain, bypassing the email domain allowlist. ⚠️ |
| `schedule_without_limit` | Deliver "All Results" (all rows) in scheduled Look/Explore deliveries (added 26.4). |
| `send_to_s3` | Deliver content to an Amazon S3 bucket. |
| `send_to_sftp` | Deliver content to an SFTP server. |
| `send_outgoing_webhook` | Deliver content to a webhook endpoint. |
| `send_to_integration` | Deliver content to third-party services via the Looker Action Hub. |

## Alerts

| Permission | Description |
|---|---|
| `create_alerts` | Create, duplicate, and delete alerts on dashboard tiles. |
| `follow_alerts` | View and follow alerts created by others. |

## Development (LookML)

| Permission | Description |
|---|---|
| `see_sql` | View the SQL tab in Explores and SQL error details. |
| `see_lookml` | Read-only access to LookML code. |
| `develop` | Make local (dev-mode) changes to LookML. |
| `deploy` | Push local LookML changes to production. |
| `support_access_toggle` | Enable/disable Looker support analyst access to the instance. |
| `manage_project_models` | Add, edit, or delete model configurations for allowed projects. |
| `use_global_connections` | Configure models with any project-scoped or instance-wide connection. |
| `manage_project_connections_restricted` | See/edit/create project-scoped DB connections with limited settings access. |
| `manage_project_connections` | Full management of project-scoped DB connections. |
| `manage_models` | Instance-wide management of model configurations (Admin-level). |
| `use_sql_runner` | Access SQL Runner to write raw SQL against connections. ⚠️ Bypasses model-level restrictions. |

## Content & Folder Management

| Permission | Description |
|---|---|
| `manage_spaces` | Create, rename, move, and delete folders (spaces). |
| `manage_homepage` | Manage/customize the instance homepage and boards. |
| `create_prefetches` | Create prefetch (pre-cached) queries for dashboards. |
| `clear_cache_refresh` | Clear cache and force query refresh on content. |
| `see_drill_overlay` | See drill-down overlays on dashboards/Looks without full explore rights. |

## Scheduling & Admin Visibility

| Permission | Description |
|---|---|
| `manage_schedules` | Admin-level management of all users' scheduled deliveries. |
| `see_schedules` | View the Schedules admin pages (all users' schedules). |
| `see_alerts` | View the Alerts admin page (all users' alerts). |
| `see_queries` | View the Queries admin page (running/completed queries instance-wide). |
| `see_logs` | View server logs in the Admin panel. |
| `see_pdts` | View the Persistent Derived Tables admin page. |
| `see_datagroups` | View the Datagroups admin page. |
| `update_datagroups` | Trigger/reset datagroups from the admin page. |
| `see_users` | View the Users admin page. |
| `sudo` | Impersonate (sudo as) other users. ⚠️ Highly sensitive. |
| `see_admin` | See select Admin panel pages without the full Admin role. |
| `see_system_activity` | Query System Activity (instance usage metadata) Explores/dashboards. |
| `see_ci` | View Continuous Integration (CI) runs, suites, and results. |
| `manage_ci` | Create/manage CI suites, CI users, and CI Git configuration. |

## Theming, Embedding & Platform

| Permission | Description |
|---|---|
| `manage_themes` | Create and manage custom themes for dashboards/embeds. |
| `manage_privatelabel` | Manage private labeling (white-label branding) settings. |
| `manage_embed_settings` | Manage embed configuration settings. |
| `embed_browse_spaces` | Embed users can browse folders within the embed context. |
| `embed_save_shared_space` | Embed users can save content to shared folders in the embed context. |
| `mobile_app_access` | Sign in and view content via the Looker mobile app. |
| `login_special_email` | Log in with email/password even when SSO (SAML/LDAP/OIDC) is enforced. |

## Gemini / Conversational Analytics

| Permission | Description |
|---|---|
| `gemini_in_looker` | Base access to Gemini AI features in Looker. |
| `chat_with_explore` | Query Explore data in natural language via Conversational Analytics. |
| `chat_with_agent` | Chat with Conversational Analytics data agents. |
| `save_agents` | Create, edit, share, and delete Conversational Analytics data agents. |
| `admin_agents` | Administer all data agents on the instance. |
| `upload_data` | Upload data files for use in Conversational Analytics. |

---

## Quick reference: "View but no export" permission set

For your sensitive-data viewer role, **include**: `access_data`, `see_lookml_dashboards`, `see_looks`, `see_user_dashboards`, `clear_cache_refresh`, `see_drill_overlay`, `mobile_app_access` (optional).

**Exclude** (all export paths): `download_with_limit`, `download_without_limit`, `schedule_look_emails`, `schedule_external_look_emails`, `schedule_without_limit`, `send_to_s3`, `send_to_sftp`, `send_outgoing_webhook`, `send_to_integration`, `create_public_looks`, `use_sql_runner`, `explore` (optional — Explore itself doesn't export, but pairs with other risks).

> ⚠️ Also disable API credentials for these users — the Looker API respects permissions, but downloads via API follow the same download permissions, so keeping them stripped covers both UI and API paths.
