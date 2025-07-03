# 🌱 GrowRight User Roles & Permissions

GrowRight is a digital crop advisory and agribusiness platform designed to serve the full spectrum of users in the agriculture ecosystem. This document outlines the main user roles, their responsibilities, and example permissions.

---

## 👤 Primary User Roles

| Role | Description | Example Permissions |
|------|-------------|---------------------|
| **Farmer** | Primary user of the advisory system. Manages farms, crops, and purchases inputs. | `view_recommendations`, `manage_farm`, `create_order`, `view_inventory`, `join_marketplace`, `request_support` |
| **Agronomist / Extension Officer** | Provides expert advice, approves recommendations, offers technical support. | `approve_recommendations`, `view_farm_data`, `respond_support`, `manage_tasks`, `create_advisory_reports` |
| **Supplier / Vendor** | Sells farm inputs via the marketplace or through direct orders. | `list_products`, `manage_inventory`, `view_orders`, `fulfill_orders`, `receive_payment` |
| **Marketplace Admin** | Manages listings, oversees payments and transactions, ensures compliance. | `approve_listings`, `resolve_disputes`, `manage_payments`, `ban_user`, `view_analytics` |
| **Farm Manager / Co-Manager** | Assists in managing farm assets, tasks, and farm workers. | `manage_tasks`, `update_assets`, `assign_workers`, `log_activity`, `record_observations` |
| **Field Worker / Technician** | Executes assigned tasks and logs completed work. | `view_tasks`, `update_task_status`, `log_work_done` |
| **Agent / Call Center Operator** | Supports onboarding, registration, and data input for users (esp. via USSD/SMS). | `impersonate_user`, `register_farmer`, `submit_data_on_behalf`, `escalate_support` |
| **System Admin** | Full access to manage users, roles, permissions, and system configurations. | `manage_roles`, `manage_permissions`, `audit_logs`, `delete_user`, `configure_settings` |

---

## 🚀 Optional / Advanced Roles

| Role | Purpose |
|------|---------|
| **Agro-Dealer** | Aggregates inventory for multiple suppliers and manages regional sales. |
| **Transporter** | Handles logistics for order fulfillment and delivery. |
| **Research Analyst** | Analyzes platform data for insights and model improvements. |
| **Cooperative Leader** | Manages farmer groups, aggregates demand and tracks performance. |

---

## 🔐 Permissions Table Example

You can create a modular permissions table like the following:

```sql
CREATE TABLE Permissions (
    PermissionId INT PRIMARY KEY IDENTITY,
    Code VARCHAR(100) UNIQUE,
    Description VARCHAR(255)
);
