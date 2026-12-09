---
title: "Tutorial: Run a PostgreSQL zone-down failover scenario"
description: Run a PostgreSQL failover scenario with Chaos Studio Workspaces. Configure scope and identity, review the scenario report, and assess recovery.
author: nikhilkaul-msft
ms.topic: tutorial
ms.date: 09/05/2026
ai-usage: ai-assisted
---

# Tutorial: Run a PostgreSQL zone-down failover scenario

Use [Chaos Studio Workspaces](chaos-studio-workspaces-overview.md) to run a PostgreSQL failover scenario in Azure Chaos Studio. In this tutorial, configure a workspace scope and managed identity, run **Compute Zone Down + PostgreSQL Failover** against test resources, and review the scenario report. Assess database and application recovery with your own monitoring and health checks.

## Prerequisites

- An Azure subscription. If you don't have one, [create a free account](https://azure.microsoft.com/free/).
- An Azure Database for PostgreSQL Flexible Server instance with [high availability enabled](/azure/postgresql/flexible-server/concepts-high-availability).
- A [user-assigned managed identity](/entra/identity/managed-identities-azure-resources/how-manage-user-assigned-managed-identities) with Contributor role on the resource group that contains your PostgreSQL instance.

> [!NOTE]
> This scenario tests high-availability failover. It skips non-HA servers and read replicas in the target scope without directly disrupting them. It doesn't simulate an availability-zone outage affecting every Azure Database for PostgreSQL Flexible Server resource in the scope.

## Create a workspace

1. In the Azure portal, search for **Chaos Studio** and select it.

   :::image type="content" source="images/search-chaos-studio.png" alt-text="Screenshot that shows searching for Chaos Studio in the Azure portal." lightbox="images/search-chaos-studio.png":::

1. Select **Create workspace**.

   :::image type="content" source="images/create-a-workspace-home-page.png" alt-text="Screenshot that shows the Create workspace button on the Chaos Studio overview page." lightbox="images/create-a-workspace-home-page.png":::

1. On the **Basics** tab, fill in your **Subscription**, **Resource group**, **Workspace name**, and **Region**. The workspace can operate on resources in any region, so choose any supported region. For **Scope type**, select **Subscriptions, Resource Groups, and Resources**.

   :::image type="content" source="images/fill-in-required-inputs.png" alt-text="Screenshot that shows the Basics tab of the Create a workspace form." lightbox="images/fill-in-required-inputs.png":::

## Configure scope

1. Under **Scope**, select **Select one or more scopes**.

1. In the **Select a scope** pane, select the subscription and resource group that contain your HA-enabled PostgreSQL instances, and then select **Apply**.

   :::image type="content" source="images/select-scope-type-and-apply.png" alt-text="Screenshot that shows the Basics tab with the Select a scope pane open and a resource group selected." lightbox="images/select-scope-type-and-apply.png":::

1. Select **Next** to continue to the **Permissions** tab.

## Configure permissions

1. For **Managed identity**, select **User assigned identity**. Use a user-assigned identity for PostgreSQL failover scenarios because it persists independently of the workspace.

1. Grant the required permissions to the identity. You need at least Reader or Contributor access on the managed identity to add it here.

1. Select **Add** to assign the identity.

   :::image type="content" source="images/configure-permissions.png" alt-text="Screenshot that shows the Permissions tab with User assigned identity selected and the Select user assigned managed identity pane open." lightbox="images/configure-permissions.png":::

## Review and create

1. Select **Review + create**.

1. Review your configuration, and then select **Create**.

   :::image type="content" source="images/review-and-create-workspace.png" alt-text="Screenshot that shows the Review + create tab with the workspace configuration and the Create button highlighted." lightbox="images/review-and-create-workspace.png":::

## Verify the workspace

1. After deployment finishes, go to the workspace's **Overview** page.

1. Confirm the **Scope** shows your resource group and the **Managed identity** is assigned.

   :::image type="content" source="images/verify-workspace-scope.png" alt-text="Screenshot that shows the workspace Overview page with scope and identity verified." lightbox="images/verify-workspace-scope.png":::

## Browse and configure a scenario

1. On the workspace's **Overview** page, select **Scenario designer**. Chaos Studio finds the resources in your scope and recommends applicable scenarios.

   :::image type="content" source="images/workspace-overview-scenario-designer.png" alt-text="Screenshot that shows the Scenario designer button on the workspace Overview page." lightbox="images/workspace-overview-scenario-designer.png":::

1. Under **Database**, find **Compute Zone Down + PostgreSQL Failover**, and then select **Use Template**.

   :::image type="content" source="images/scenarios-page-compute-zone-down-failovers.png" alt-text="Screenshot that shows the PostgreSQL failover scenario template on the Designer page." lightbox="images/scenarios-page-compute-zone-down-failovers.png":::

1. In the **Configure scenario** pane, enter a **Scenario name**. Under **Configuration Details**, enter a configuration **Name**, and then set the **Duration** under **Configuration Parameters**.

   :::image type="content" source="images/save-configuration.png" alt-text="Screenshot that shows the Configure scenario pane with scenario name, configuration name, and duration fields, and the Save scenario button highlighted." lightbox="images/save-configuration.png":::

## Run the scenario

1. Select **Save scenario**. The page refreshes and opens **My scenarios**.

1. Select your saved scenario. Under **Configurations**, select **Run** for the configuration.

   :::image type="content" source="images/my-library-and-run-scenario.png" alt-text="Screenshot that shows a saved scenario and the Run button for its configuration on the My scenarios page." lightbox="images/my-library-and-run-scenario.png":::

   > [!IMPORTANT]
   > After you select **Run**, wait for the scenario run page to appear. You might need to refresh the portal. Don't select **Run** again — the scenario is already queued and a duplicate run could affect your resources.

1. Monitor the run progress on the scenario run page.

   :::image type="content" source="images/running-scenario.png" alt-text="Screenshot that shows the scenario in a running state." lightbox="images/running-scenario.png":::

## Review the scenario report

1. When the scenario status shows **Succeeded**, select **Generate report**.

   :::image type="content" source="images/scenario-in-succeeded-status.png" alt-text="Screenshot that shows the scenario with Succeeded status and the Generate report button highlighted." lightbox="images/scenario-in-succeeded-status.png":::

1. Review the report to see which actions ran, their durations, and whether each action succeeded.

   :::image type="content" source="images/chaos-run-report.png" alt-text="Screenshot that shows the rendered Scenario Run Report with run details." lightbox="images/chaos-run-report.png":::

   For more information about what each section of the report means, see [Scenario reports](chaos-studio-scenario-reports.md).

## Clean up resources

If you created the workspace only for this tutorial, delete it by going to the workspace resource and selecting **Delete**. Deleting the workspace doesn't affect your PostgreSQL instances.

## Next steps

- [What is a Chaos Studio Workspace?](chaos-studio-workspaces-overview.md)
- [Scenario catalog](chaos-studio-scenarios.md)
- [Scenario reports](chaos-studio-scenario-reports.md)
- [High availability in Azure Database for PostgreSQL](/azure/postgresql/flexible-server/concepts-high-availability)
