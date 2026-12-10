---
title: Configure anonymous OTLP ingestion with ingestion IDs
description: Learn how to enable OTLP ingestion in Azure Monitor without using Entra authentication, configure your exporter, and secure the ingestion ID.
ms.date: 12/08/2026
ms.topic: tutorial
ai-usage: ai-assisted
---

# Tutorial: Configure anonymous OTLP ingestion in Azure Monitor using ingestion IDs (Preview)

> [!IMPORTANT]
> This feature is in preview. Preview features are provided without a service-level agreement and aren't recommended for production workloads. For more information, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

Azure Monitor OTLP ingestion can now accept data using an ingestion ID header instead of Microsoft Entra ID authentication. You don't need to deploy and maintain your own OpenTelemetry Collector with the Entra authentication extension to send data.

> [!NOTE]
> OTLP ingestion using ingestion IDs supports logs and traces only. Metrics aren't supported.

This approach is especially useful for third-party exporters, such as coding agents, that can export OTLP directly but have no Entra identity that can be authorized.

> [!IMPORTANT]
> Ingestion with an ingestion ID is more flexible than the Entra authentication path, with the tradeoff of being less secure. Continue to use Entra authentication whenever your exporter supports it.

In this tutorial, you:

- Enable OTLP ingestion using ingestion IDs on an Application Insights resource or a data collection rule (DCR)
- Find the generated ingestion ID
- Configure your OTLP exporter to send the ingestion ID
- Apply security best practices for the ingestion ID

## Prerequisites

- An Application Insights resource or a data collection rule (DCR) that you manage yourself.

## Register the preview feature

1. Sign in and select the target subscription. Replace `<subscription-name>` with your subscription name.

   ```bash
   az login
   az account set --subscription "<subscription-name>"
   ```

1. Register for the feature flag for API version 2026-11-01-preview:

   ```bash
   az feature register --namespace Microsoft.Insights --name OtlpEnableUnauthenticatedIngestion
   ```

1. Check the registration state:

   ```bash
   az feature show --namespace Microsoft.Insights --name OtlpEnableUnauthenticatedIngestion --query "properties.state" -o tsv
   ```

1. Re-register the provider so the change takes effect:

   ```bash
   az provider register --namespace Microsoft.Insights
   ```

## Enable ingestion by using ingestion IDs with Application Insights

If you use Application Insights, enable OTLP ingestion by using ingestion IDs on the resource. This change updates the DCRs used for ingestion with a new property.

Set the `enableUnauthenticatedOtlpIngestion` property to `true`. This property is `false` by default. When this property is `true`, the DCR `enableUnauthenticatedIngestion` property stays in sync with the Application Insights disable local authentication setting.

Preserve the existing Application Insights configuration and add the following properties by using your preferred tool, such as the REST API, Azure CLI, ARM templates, Bicep, or Terraform. 

   ```json
   "properties": {
     "DisableLocalAuth": false,
     "EnableUnauthenticatedOtlpIngestion": true
   }
   ```
## Enable ingestion by using ingestion IDs with a DCR

To ingest OTLP data without using Application Insights, update the DCR programmatically by using your preferred tool, such as the REST API, Azure CLI, ARM templates, Bicep, or Terraform. This option supports origin filtering by using `allowedOrigins`.

1. Retrieve the DCR definition or locate its infrastructure-as-code configuration.
1. Add the following properties, adapting the JSON example to your tool's syntax. Preserve the existing DCR configuration and replace the name and origins with your own values.

   ```json
   "properties": {
     "enableUnauthenticatedIngestion": true,
     "unauthenticatedIngestion": {
       "ingestionIds": [
         {
           "name": "otlp-ingestion",
           "allowedOrigins": [
             "https://contoso.com",
             "https://app.contoso.com:8443"
           ]
         }
       ]
     }
   }
   ```

1. Apply the updated DCR configuration by using your chosen tool.

## Find the ingestion ID value

You don't create the ingestion ID key value yourself. Azure Monitor generates it automatically when you create the ingestion ID name property.

1. Open the data collection rule (DCR).
1. Look under `unauthenticatedIngestion` > `ingestionIds`. The generated value appears as `ingestionId` alongside its `name` and `createdDate`.

   ```json
   "enableUnauthenticatedIngestion": true,
   "unauthenticatedIngestion": {
     "ingestionIds": [
       {
         "name": "otlp-ingestion",
         "ingestionId": "xxxxxxxxxxxxxxxxxxxxxxxxxx",
         "createdDate": "2026-11-16T23:53:22.4912844Z"
       }
     ]
   }
   ```

1. Copy the `ingestionId` value.

## Configure your OTLP exporter

Send the ingestion ID as an OTLP exporter header named `azmonitor_ingestion_id`. Use the standard OpenTelemetry exporter headers setting, `OTEL_EXPORTER_OTLP_HEADERS`, which takes a comma-separated list of `key=value` pairs.

1. Set the `OTEL_EXPORTER_OTLP_HEADERS` environment variable.

   ```bash
   export OTEL_EXPORTER_OTLP_HEADERS="azmonitor_ingestion_id=<your-ingestion-id>"
   ```

1. Replace `<your-ingestion-id>` with the ingestion ID from your Application Insights resource or DCR. If you already set other headers, separate them with commas.

## Ingestion ID scenarios

Use ingestion IDs when you need to ingest data from untrusted sources, such as edge devices and client apps. Keep in mind data pollution risks from disclosure of the ingestion ID, and consider using origin filtering if appropriate for your scenario.  Anyone who has the ingestion ID can send data into Azure Monitor. If the ingestion ID is compromised, unauthorized sources can use it to send data. Use Microsoft Entra instead of anonymous ingestion where possible to have an authenticated data flow.

- The ingestion ID is a unique identifier used by the ingestion service to associate telemetry to a specific DCR. Ingestion IDs aren't security tokens or security keys.
- Use a separate ingestion ID for each sender or environment, so you can rotate one without affecting the others (DCR option).
- Restrict `allowedOrigins` to the origins you expect (DCR option).
- Prefer Microsoft Entra authentication wherever the sender supports it.

## Related content

- [Ingest OTLP data into Azure Monitor by using OTel Collector](../containers/opentelemetry-protocol-ingestion.md)