---
title: Manage access to Log Analytics workspaces
description: This article explains how you can manage access to data stored in a Log Analytics workspace in Azure Monitor by using resource, workspace, or table-level permissions.
ms.topic: how-to
ms.reviewer: tylerkight, luisaal
ms.date: 12/02/2026
ms.custom: devx-track-azurepowershell

---

# Manage access to Log Analytics workspaces

The factors that determine which data you can access in a Log Analytics workspace are:

* The settings on the workspace itself.
* Your access permissions to resources that send data to the workspace.
* The method used to access the workspace.

This article describes how to manage access to data in a Log Analytics workspace.

## Overview

The factors that define the data you can access are described in the following table. Each factor is further described in the sections that follow.

| Factor                                                 | Description                                                                                                                                              |
|:-------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Access mode](#access-mode)                            | Method used to access the workspace. Defines the scope of the data available and the access control mode that's applied.                                 |
| [Access control mode](#access-control-mode)            | Setting on the workspace that defines whether permissions are applied at the workspace or resource level.                                                |
| [Azure role-based access control (RBAC)](#azure-rbac)  | Permissions applied to individuals or groups of users for the workspace or resource sending data to the workspace. Defines what data you have access to. |
| [Granular RBAC](#set-granular-rbac)                        | Optional permissions that define table and row-level access based on conditions. Applies to all access modes, but should only be used with workspace access control mode.   |
| [Table-level Azure RBAC](#set-table-level-read-access) | Optional permissions that define specific data types in the workspace that you can access. Applies to all access modes or access control modes.   |

## Access mode

The *access mode* refers to how you access a Log Analytics workspace and defines the data you can access during the current session. The mode is determined according to the [scope](scope.md) you select in Log Analytics.

There are two access modes:

* **Workspace-context**: You can view all logs in the workspace for which you have permission. Queries in this mode are scoped to all data in tables that you have access to in the workspace. This access mode is used when logs are accessed with the workspace as the scope, such as when you select **Logs** on the **Azure Monitor** menu in the Azure portal.

* **Resource-context**: When you access the workspace for a particular resource, resource group, or subscription, such as when you select **Logs** from a resource menu in the Azure portal, you can view logs for only resources in all tables that you have access to. Queries in this mode are scoped to only data associated with that resource. This mode also enables granular Azure RBAC. Workspaces use a resource-context log model where every log record emitted by an Azure resource is automatically associated with this resource.

Records are only available in resource-context queries if they're associated with the relevant resource. To check this association, run a query and verify that the [_ResourceId](./log-standard-columns.md#_resourceid-column) column is populated.

There are known limitations with the following resources:

* **Computers outside of Azure**: Resource-context is only supported with [Azure Arc for servers](/azure/azure-arc/servers/).
* **Application Insights**: Supported for resource-context only when using a [workspace-based Application Insights resource](../app/create-workspace-resource.md).
* **Azure Service Fabric**
* **Basic** and **Auxiliary** tables: Resource-context only supports tables in the Analytics plan. Queries that include Basic or Auxiliary tables require a Log Analytics workspace as the scope.

### Compare access modes

The following table summarizes the access modes:

| Issue | Workspace-context | Resource-context |
|:------|:------------------|:-----------------|
| Who is each model intended for? | Central administration.<br>Administrators who need to configure data collection and users who need access to a wide variety of resources. Also currently required for users who need to access logs for resources outside of Azure. | Application teams.<br>Administrators of Azure resources being monitored. Allows them to focus on their resource without filtering. |
| What does a user require to view logs? | Permissions to the workspace.<br>See "Workspace permissions" in [Manage access using workspace permissions](#azure-rbac). | Read access to the resource.<br>See "Resource permissions" in [Manage access using Azure permissions](#azure-rbac). Permissions can be inherited from the resource group or subscription or directly assigned to the resource. Permission to the logs for the resource will be automatically assigned. The user doesn't require access to the workspace. |
| What is the scope of permissions? | Workspace.<br>Users with access to the workspace can query all logs in the workspace from tables they have permissions to. See [Set table-level read access](#set-table-level-read-access). | Azure resource.<br>Users can query logs for specific resources, resource groups, or subscriptions they have access to in any workspace, but they can't query logs for other resources. |
| How can a user access logs? | On the **Azure Monitor** menu, select **Logs**.<br><br>Select **Logs** from **Log Analytics workspaces**.<br><br>From Azure Monitor [workbooks](../best-practices-analysis.md#azure-workbooks) when the Log Analytics workspace is selected for resource type. | Select **Logs** on the menu for the Azure resource. Users will have access to data for that resource.<br><br>Select **Logs** on the **Azure Monitor** menu. Users will have access to data for all resources they have access to.<br><br>Select **Logs** from **Log Analytics workspaces**, if users have access to the workspace.<br><br>From Azure Monitor [workbooks](../best-practices-analysis.md#azure-workbooks) when the resource is selected for resource type. |

## Access control mode

The *access control mode* is a setting on each workspace that defines how permissions are determined for the workspace.

* **Require workspace permissions**. This control mode doesn't allow granular Azure RBAC. To access the workspace, the user must be [granted permissions to the workspace](#azure-rbac) or to [specific tables](#set-table-level-read-access).

    If a user accesses the workspace in [workspace-context mode](#access-mode), they have access to all data in any table they've been granted access to. If a user accesses the workspace in [resource-context mode](#access-mode), they have access to only data for that resource in any table they've been granted access to.

    This setting is the default for all workspaces created before March 2019.

* **Use resource or workspace permissions**. This control mode allows granular Azure RBAC. Users can be granted access to only data associated with resources they can view by assigning Azure `read` permission.

    When a user accesses the workspace in [workspace-context mode](#access-mode), workspace permissions apply. When a user accesses the workspace in [resource-context mode](#access-mode), only resource permissions are verified, and workspace permissions are ignored. Enable Azure RBAC for a user by removing them from workspace permissions and allowing their resource permissions to be recognized.

    This setting is the default for all workspaces created after March 2019.

    > [!NOTE]
    > If a user has only resource permissions to the workspace, they can only access the workspace by using resource-context mode assuming the workspace access mode is set to **Use resource or workspace permissions**.

### Configure access control mode for a workspace

# [Azure portal](#tab/portal)

View the current workspace access control mode on the **Overview** page for the workspace in the **Log Analytics workspace** menu.

:::image type="content" source="media/manage-access/view-access-control-mode.png" lightbox="media/manage-access/view-access-control-mode.png" alt-text="Screenshot that shows the workspace access control mode.":::

Change this setting on the **Properties** page of the workspace. If you don't have permissions to configure the workspace, changing the setting is disabled.

:::image type="content" source="media/manage-access/change-access-control-mode.png" lightbox="media/manage-access/change-access-control-mode.png" alt-text="Screenshot that shows changing workspace access mode.":::

# [PowerShell](#tab/powershell)

Use the following command to view the access control mode for all workspaces in the subscription:

```powershell
Get-AzResource -ResourceType Microsoft.OperationalInsights/workspaces -ExpandProperties | foreach {$_.Name + ": " + $_.Properties.features.enableLogAccessUsingOnlyResourcePermissions}
```

The output should resemble the following:

```
DefaultWorkspace38917: True
DefaultWorkspace21532: False
```

A value of `False` means the workspace is configured with *workspace-context* access mode. A value of `True` means the workspace is configured with *resource-context* access mode.

> [!NOTE]
> If a workspace is returned without a Boolean value and is blank, this result also matches the results of a `False` value.

Use the following script to set the access control mode for a specific workspace to *resource-context* permission:

```powershell
$WSName = "my-workspace"
$Workspace = Get-AzResource -Name $WSName -ExpandProperties
if ($Workspace.Properties.features.enableLogAccessUsingOnlyResourcePermissions -eq $null)
    { $Workspace.Properties.features | Add-Member enableLogAccessUsingOnlyResourcePermissions $true -Force }
else
    { $Workspace.Properties.features.enableLogAccessUsingOnlyResourcePermissions = $true }
Set-AzResource -ResourceId $Workspace.ResourceId -Properties $Workspace.Properties -Force
```

Use the following script to set the access control mode for all workspaces in the subscription to *resource-context* permission:

```powershell
Get-AzResource -ResourceType Microsoft.OperationalInsights/workspaces -ExpandProperties | foreach {
if ($_.Properties.features.enableLogAccessUsingOnlyResourcePermissions -eq $null)
    { $_.Properties.features | Add-Member enableLogAccessUsingOnlyResourcePermissions $true -Force }
else
    { $_.Properties.features.enableLogAccessUsingOnlyResourcePermissions = $true }
Set-AzResource -ResourceId $_.ResourceId -Properties $_.Properties -Force
}
```

# [Resource Manager](#tab/arm)

To configure the access mode in an Azure Resource Manager template, set the **enableLogAccessUsingOnlyResourcePermissions** feature flag on the workspace to one of the following values:

* **false**: Set the workspace to *workspace-context* permissions. This setting is the default if the flag isn't set.
* **true**: Set the workspace to *resource-context* permissions.

---

## Azure RBAC

Access to a workspace is managed by using [Azure RBAC](/azure/role-based-access-control/role-assignments-portal). To grant access to the Log Analytics workspace by using Azure permissions, follow the steps in [Assign Azure roles to manage access to your Azure subscription resources](/azure/role-based-access-control/role-assignments-portal).

### Workspace permissions

Each workspace can have multiple accounts associated with it. Each account can have access to multiple workspaces. The following table lists the Azure permissions for different workspace actions:

| Action | Azure permissions needed | Notes |
|--------|--------------------------|-------|
| Change the pricing tier. | `Microsoft.OperationalInsights/workspaces/*/write` | |
| Create a workspace in the Azure portal. | `Microsoft.Resources/deployments/*` <br> `Microsoft.OperationalInsights/workspaces/*` | |
| View workspace basic properties and enter the workspace pane in the portal. | `Microsoft.OperationalInsights/workspaces/read` | |
| Query logs by using any interface. | `Microsoft.OperationalInsights/workspaces/query/read` | |
| Access all log types by using queries. | `Microsoft.OperationalInsights/workspaces/query/*/read` | |
| Access a specific log table - legacy method | `Microsoft.OperationalInsights/workspaces/query/<table_name>/read` | |
| Read the workspace keys to allow sending logs to this workspace. | `Microsoft.OperationalInsights/workspaces/sharedKeys/action` | |
| Create or update a summary rule | `Microsoft.Operationalinsights/workspaces/summarylogs/write` | |
| Add and remove monitoring solutions. | `Microsoft.Resources/deployments/*`<br>`Microsoft.OperationalInsights/*`<br>`Microsoft.OperationsManagement/*`<br>`Microsoft.Automation/*`<br>`Microsoft.Resources/deployments/*/write`<br><br>These permissions need to be granted at resource group or subscription level. | |
| View data in the **Backup** and **Site Recovery** solution tiles. | Administrator/Co-administrator<br><br>Accesses resources deployed by using the classic deployment model. | |
| Run a search job. | `Microsoft.OperationalInsights/workspaces/tables/write`<br>`Microsoft.OperationalInsights/workspaces/searchJobs/write` | |
| Restore data from long-term retention. | `Microsoft.OperationalInsights/workspaces/tables/write`<br>`Microsoft.OperationalInsights/workspaces/restoreLogs/write` | |
| Create or edit Summary rule | Microsoft.Operationalinsights/workspaces/summarylogs/write | |

### Built-in roles

Assign users to these roles to give them access at different scopes:

* **Subscription**: Access to all workspaces in the subscription
* **Resource group**: Access to all workspaces in the resource group
* **Resource**: Access to only the specified workspace

Create assignments at the resource level (workspace) to ensure accurate access control. Use [custom roles](/azure/role-based-access-control/custom-roles) to create roles with the specific permissions needed.

> [!NOTE]
> To add and remove users to a user role, you must have `Microsoft.Authorization/*/Delete` and `Microsoft.Authorization/*/Write` permission.

#### Privileged Monitoring Data Reader

Provides access to [protected tables](#protected-tables-preview). It's ideal for granting access to protected tables without providing broader access to the workspace or other data. For more information on protected tables, see [Configure protected tables in Azure Monitor Logs](protected-tables-configure.md).

| Type | Permission | Description |
|------|------------|-------------|
| `Actions` | `Microsoft.OperationalInsights/workspaces/query/read` | Run queries over the data in a workspace |
| `Actions` | `Microsoft.OperationalInsights/workspaces/read` | Read existing workspaces |
| `DataActions` | `Microsoft.OperationalInsights/workspaces/tables/data/read` | Read data access to workspaces, or more fine-grained data entities, such as specific tables or rows when used with granular RBAC. Required to access protected tables. |

A condition is included in the role assignment that allows access to all tables with a `protectionLevel` of `Protected` and `General`.

#### Log Analytics Data Reader

Provide the bare minimum permissions needed to run queries and see metadata with the Log Analytics Data Reader role. It's an ideal role for granular RBAC which uses role assignment conditions to further control access to data at the **table** and **row** level. For more information, see [granular RBAC](granular-rbac-log-analytics.md#role-selection).

| Type | Permission | Description |
|------|------------|-------------|
| `Actions` | `Microsoft.OperationalInsights/workspaces/query/read` | Run queries over the data in a workspace |
| `Actions` | `Microsoft.OperationalInsights/workspaces/read` | Read existing workspaces |
| `DataActions` | `Microsoft.OperationalInsights/workspaces/tables/data/read` | Read data access to workspaces, or more fine-grained data entities, such as specific tables or rows when used with granular RBAC |


#### Log Analytics Reader

Members of the Log Analytics Reader role can view all monitoring data and monitoring settings, including the configuration of Azure diagnostics on all Azure resources. Allows members to view all data about resources within the assigned scope, including:

* View and search all monitoring data.
* View monitoring settings, including viewing the configuration of Azure diagnostics on all Azure resources.

The Log Analytics Reader role includes the following Azure actions:

| Type | Permission | Description |
|------|------------|-------------|
| Action | `*/read` | Ability to view all Azure resources and resource configuration.<br>Includes viewing:<br>- Virtual machine extension status.<br>- Configuration of Azure diagnostics on resources.<br>- All properties and settings of all resources.<br><br>For workspaces, allows full unrestricted permissions to read the workspace settings and query data. See more granular options in the preceding list. |
| Action | `Microsoft.Support/*` | Ability to open support cases. |
| Not Action | `Microsoft.OperationalInsights/workspaces/sharedKeys/read` | Prevents reading of workspace key required to use the data collection API and to install agents. This prevents the user from adding new resources to the workspace. |

> [!NOTE]
> The Azure portal doesn't support adding or editing custom conditions for Log Analytics Data Reader because the role already has a built-in condition. The **Conditions** tab is disabled when you assign this role. You can still add or edit custom role assignment conditions by using ARM templates, the REST API, or other programmatic methods.


#### Log Analytics Contributor

Members of the Log Analytics Contributor role can:

* Read all monitoring data granted by the Log Analytics Reader role.
* Edit monitoring settings for Azure resources, including:
    * Adding the VM extension to VMs.
    * Configuring Azure diagnostics on all Azure resources.
* Create and configure Automation accounts. Permission must be granted at the resource group or subscription level.
* Add and remove management solutions. Permission must be granted at the resource group or subscription level.
* Read storage account keys.
* Configure the collection of logs from Azure Storage.
* Configure data export rules.
* [Run a search job.](search-jobs.md)
* [Restore data from long-term retention.](restore.md)

> [!WARNING]
> You can use the permission to add a virtual machine extension to a virtual machine to gain full control over a virtual machine.

The Log Analytics Contributor role includes the following Azure actions:

| Permission | Description |
|------------|-------------|
| `*/read` | Ability to view all Azure resources and resource configuration.<br><br>Includes viewing:<br>- Virtual machine extension status.<br>- Configuration of Azure diagnostics on resources.<br>- All properties and settings of all resources.<br><br>For workspaces, allows full unrestricted permissions to read the workspace settings and query data. See more granular options in the preceding list. |
| `Microsoft.Automation/automationAccounts/*` | Ability to create and configure Azure Automation accounts, including adding and editing runbooks. |
| `Microsoft.ClassicCompute/virtualMachines/extensions/*`<br>`Microsoft.Compute/virtualMachines/extensions/*` | Add, update, and remove virtual machine extensions, including legacy agents. |
| `Microsoft.ClassicStorage/storageAccounts/listKeys/action`<br>`Microsoft.Storage/storageAccounts/listKeys/action` | View the storage account key. Required to configure Log Analytics to read logs from Azure Storage accounts. |
| `Microsoft.Insights/alertRules/*` | Add, update, and remove alert rules. |
| `Microsoft.Insights/diagnosticSettings/*` | Add, update, and remove diagnostics settings on Azure resources. |
| `Microsoft.OperationalInsights/*` | Add, update, and remove configuration for Log Analytics workspaces. To edit workspace advanced settings, user needs `Microsoft.OperationalInsights/workspaces/write`. |
| `Microsoft.OperationsManagement/*` | Add and remove management solutions. |
| `Microsoft.Resources/deployments/*` | Create and delete deployments. Required for adding and removing solutions, workspaces, and automation accounts. |
| `Microsoft.Resources/subscriptions/resourcegroups/deployments/*` | Create and delete deployments. Required for adding and removing solutions, workspaces, and automation accounts. |

### Resource permissions

To read data from or send data to a workspace in the [resource context](#access-mode), you need these permissions on the resource:

| Permission                                                                                         | Description                                                                         |
|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `Microsoft.Insights/logs/*/read`                                                                   | Ability to view all log data for the resource                                       |
| `Microsoft.Insights/logs/<tableName>/read`<br>Example:<br>`Microsoft.Insights/logs/Heartbeat/read` | Ability to view specific table for this resource - legacy method                    |
| `Microsoft.Insights/diagnosticSettings/write`                                                      | Ability to configure diagnostics setting to allow setting up logs for this resource |

The `/read` permission is usually granted from a role that includes _\*/read or_ _\*_ permissions, such as the built-in [Reader](/azure/role-based-access-control/built-in-roles#reader) and [Contributor](/azure/role-based-access-control/built-in-roles#contributor) roles. Custom roles that include specific actions or dedicated built-in roles might not include this permission.

### Custom role examples

In addition to using the built-in roles for a Log Analytics workspace, you can create custom roles to assign more granular permissions. Here are some common examples.

**Example 1: Grant a user permission to read log data from their resources.**

* Configure the workspace access control mode to *use workspace or resource permissions*.
* Grant users `*/read` or `Microsoft.Insights/logs/*/read` permissions to their resources. If they're already assigned the [Log Analytics Reader](/azure/role-based-access-control/built-in-roles/analytics#log-analytics-reader) role on the workspace, it's sufficient.

**Example 2: Grant a user permission to read log data from their resources and run a search job.**

* Configure the workspace access control mode to *use workspace or resource permissions*.
* Grant users `*/read` or `Microsoft.Insights/logs/*/read` permissions to their resources. If they're already assigned the [Log Analytics Reader](/azure/role-based-access-control/built-in-roles/analytics#log-analytics-reader) role on the workspace, it's sufficient.
* Grant users the following permissions on the workspace:
    * `Microsoft.OperationalInsights/workspaces/tables/write`: Required to be able to create the search results table (_SRCH).
    * `Microsoft.OperationalInsights/workspaces/searchJobs/write`: Required to allow executing the search job operation. 

**Example 3: Grant a user permission to read log data from their resources and configure their resources to send logs to the Log Analytics workspace.**

* Configure the workspace access control mode to *use workspace or resource permissions*.
* Grant users the following permissions on the workspace: `Microsoft.OperationalInsights/workspaces/read` and `Microsoft.OperationalInsights/workspaces/sharedKeys/action`. With these permissions, users can't perform any workspace-level queries. They can only enumerate the workspace and use it as a destination for diagnostic settings or agent configuration.
* Grant users the following permissions to their resources: `Microsoft.Insights/logs/*/read` and `Microsoft.Insights/diagnosticSettings/write`. If they're already assigned the [Log Analytics Contributor](/azure/role-based-access-control/built-in-roles/analytics#log-analytics-contributor) role, assigned the Reader role, or granted `*/read` permissions on this resource, it's sufficient.

**Example 4: Grant a user permission to read log data from their resources, but not to send logs to the Log Analytics workspace or read security events.**

* Configure the workspace access control mode to *use workspace or resource permissions*.
* Grant users the following permissions to their resources: `Microsoft.Insights/logs/*/read`.
* Add the following NonAction to block users from reading the SecurityEvent type: `Microsoft.Insights/logs/SecurityEvent/read`. The NonAction shall be in the same custom role as the action that provides the read permission (`Microsoft.Insights/logs/*/read`). If the user inherits the read action from another role that's assigned to this resource or to the subscription or resource group, they could read all log types. This scenario is also true if they inherit `*/read` that exists, for example, with the Reader or Contributor role.

**Example 5: Grant a user permission to read log data from their resources and all Microsoft Entra sign-in and read Update Management solution log data in the Log Analytics workspace.**

* Configure the workspace access control mode to *use workspace or resource permissions*.
* Grant users the following permissions on the workspace:
    * `Microsoft.OperationalInsights/workspaces/read`: Required so the user can enumerate the workspace and open the workspace pane in the Azure portal
    * `Microsoft.OperationalInsights/workspaces/query/read`: Required for every user that can execute queries
    * `Microsoft.OperationalInsights/workspaces/query/SigninLogs/read`: To be able to read Microsoft Entra sign-in logs
    * `Microsoft.OperationalInsights/workspaces/query/Update/read`: To be able to read Update Management solution logs
    * `Microsoft.OperationalInsights/workspaces/query/UpdateRunProgress/read`: To be able to read Update Management solution logs
    * `Microsoft.OperationalInsights/workspaces/query/UpdateSummary/read`: To be able to read Update Management logs
    * `Microsoft.OperationalInsights/workspaces/query/Heartbeat/read`: Required to be able to use Update Management solutions
    * `Microsoft.OperationalInsights/workspaces/query/ComputerGroup/read`: Required to be able to use Update Management solutions
    * Grant users the following permissions to their resources: `*/read`, assigned to the Reader role, or `Microsoft.Insights/logs/*/read`

**Example 6: Restrict a user from restoring data from long-term retention.**

* Configure the workspace access control mode to *use workspace or resource permissions*.
* Assign the user to the [Log Analytics Contributor](/azure/role-based-access-control/built-in-roles/analytics#log-analytics-contributor) role.
* Add the following NonAction to block users from restoring data from long-term retention: `Microsoft.OperationalInsights/workspaces/restoreLogs/write`

## Set granular RBAC

This is the recommended method for table and row-level access control. For more information, see [Granular role-based access control (RBAC) in Azure Monitor](granular-rbac-log-analytics.md).

## Set table-level read access

Granular RBAC has all the capabilities of table-level read access. The best practice for new access control configuration is to implement granular RBAC. To reference the method that only does table-level control, see [Manage table-level read access](manage-table-access.md).

## Protected tables (preview)

Protected tables provide a "deny by default" isolation model for sensitive telemetry in your Log Analytics workspace. Use protected tables to restrict access to data that contains PII, PHI, financial records, AI prompts and responses, or other regulated content.

Every Log Analytics table has a `protectionLevel` property with two possible values:

| Protection level | Behavior |
|---|---|
| `General` (default) | Standard access. Users with Reader, Monitoring Reader, or other read roles can query this table. |
| `Protected` | Restricted access. Non-privileged standard roles can't access the data. Only roles using the supported `DataActions` with explicit access granted through ABAC conditions on the `protectionLevel` attribute gain access. |

When you set a table to `Protected`, users who previously had access through workspace-level or resource-level read roles no longer see data from that table unless they receive an explicit grant.

### How protected table access works

Access to protected tables uses the same ABAC condition framework as [granular RBAC](granular-rbac-log-analytics.md), with conditions targeting the `protectionLevel` attribute. Azure Monitor provides a built-in role designed for this scenario:

**Privileged Monitoring Data Reader** grants access to all protected tables. Assign this role at any scope (subscription, resource group, workspace, or resource). It works with [Microsoft Entra Privileged Identity Management (PIM)](/entra/id-governance/privileged-identity-management/pim-configure) for time-bound and just-in-time access. The Azure portal doesn't support adding ABAC conditions to this role because it already has built-in conditions. To add custom conditions, use ARM templates, the REST API, or other programmatic methods.

For more targeted access, create custom roles with ABAC conditions that combine table name and protection level filters. For configuration steps, see [Configure protected tables in Azure Monitor Logs](protected-tables-configure.md).

### Access methods

Protected table access uses different `DataActions` and ABAC attributes depending on whether the query runs in workspace context or resource context.

**Workspace-centric access:**

| Component | Value |
|---|---|
| `DataActions` | `Microsoft.OperationalInsights/workspaces/tables/data/read` |
| ABAC attribute | `Microsoft.OperationalInsights/workspaces/tables:protectionLevel` |

**Resource-centric access:**

| Component | Value |
|---|---|
| `DataActions` | `Microsoft.Insights/logs/data/read` |
- **No hard errors for unauthorized queries.** Queries against protected tables succeed but return no data when the caller lacks access. The query doesn't return a 400 or 403 error.

### DataActionsOnly mode

Enable `DataActionsOnly` mode on a workspace by setting the `dataAuthorizationMode` property. When enabled, control plane roles such as Reader and Monitoring Reader (and any custom role using control plane actions to grant access) no longer grant implicit data access. Only `DataActions` provide access to log data. This setting strengthens protected tables by closing the path where control plane permissions could bypass data plane restrictions.

For configuration steps, see [Enable DataActionsOnly mode](protected-tables-configure.md#enable-dataactionsonly-mode).

### Behavior

Keep the following behavior details in mind when working with protected tables:

- **No hard errors for unauthorized queries.** Queries against protected tables succeed but return no data when the caller lacks access. The query doesn't return a 400 or 403 error.
- **Schema remains visible.** Table metadata, including column names and types, is accessible regardless of the protection level. Only data rows are restricted.
- **Data-movement operations are blocked.** Export, sharing, search jobs, and other operations that move data from protected tables fail unless the caller has full access to the relevant tables.
- **Alert rules require managed identity for protected table access.** Resource-centric and Application Insights-centric alert rules continue to run but lose access to protected tables and to any workspace with the authorization model set to DataAction-only. Workspace-centric alerts aren't affected. To query protected tables from alert rules, configure the alert rule with a managed identity and grant that identity the appropriate role with ABAC conditions.
- **Custom roles need explicit ABAC conditions.** Custom roles can grant access to protected tables if they include any of the supported `DataActions`. The role assignment must include an ABAC condition that explicitly references the `protectionLevel` attribute with the desired access defined. Without this condition, the assignment might grant access to protected data.

### Limitations (preview)

The following limitations apply during the preview:

| Limitation | Details |
|---|---|
| Per-workspace granularity only | Configure protection level per table within a workspace. To isolate data per resource that has data in multiple workspaces, set the table as protected in each workspace. |
| Cross-workspace queries not supported | The `app()` and `workspace()` functions for cross-workspace queries don't yet support protected tables. |

### Related content

- [Configure protected tables in Azure Monitor Logs](protected-tables-configure.md)
- [Granular RBAC in Azure Monitor](granular-rbac-log-analytics.md)

## Next steps

* See [Log Analytics agent overview](../agents/log-analytics-agent.md) to gather data from computers in your datacenter or other cloud environment.
* See [Collect data about Azure virtual machines](../vm/monitor-virtual-machine.md) to configure data collection from Azure VMs.
