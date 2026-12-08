---
title: Azure Monitor Agent extension versions
description: Release notes and version history for the Azure Monitor Agent virtual machine extension, including Windows, Linux, and metrics updates.
ms.topic: release-notes
ms.date: 12/03/2026
ms.custom: references_region
ms.reviewer: shseth, nmangum
ai-usage: ai-assisted
# customer intent: As a cloud administrator, I want to know the version history of the Azure Monitor Agent extension so that I can manage updates and compatibility.
---

# Azure Monitor Agent extension versions

This article describes the version details for the Azure Monitor Agent (AMA) virtual machine extension. This extension deploys the agent on virtual machines, scale sets, and Arc-enabled servers (on-premises servers with Azure Arc agent installed).

> [!IMPORTANT]
> Microsoft supports Azure Monitor Agent versions released **within the last year only**. Update to a version within this period. Microsoft releases all bug fixes in the latest version only.

## Release cadence and rollout timeline

Microsoft periodically releases new agent versions to deliver security updates, reliability improvements, and new features. These versions follow a monthly cadence and use [Azure Safe Deployment Practices](https://azure.microsoft.com/blog/advancing-safe-deployment-practices/) for deployment.

### Release notes availability

Microsoft publishes release notes as soon as the rollout begins. Therefore, you might see versions listed here that aren't visible in your region for an ongoing rollout.

### When can I see a new version?

Once Microsoft releases a new version, it rolls out progressively across Azure regions through automatic updates. 

- The monthly rollout for **Windows and Linux versions are separate and start on different dates**. Refer to specific version details further in this article for the start date.
- Across Azure VMs, Virtual Machine Scale Sets, and Arc-enabled servers **within the same region, a new version becomes available for both manual and automatic updates (if enabled) at the same time** as part of coordinated rollout process.
- Rollouts happen region by region, and it can take **4–6 weeks** from the start of the rollout before the version is available in all supported regions.
- During the rollout period, resources in different regions **might see or run different agent versions until the rollout is complete**.

For more information, see [Azure Monitor Agent installation and management guidance](azure-monitor-agent-overview.md).

### Recommendation

For most scenarios, [enable automatic extension updates](/azure/virtual-machines/automatic-extension-upgrade) to ensure your systems stay current with supported versions.

## Version summary

> [!IMPORTANT]
> The monthly rollout for Windows and Linux versions are separate and start on different dates. For the start date, see the version details further below.
> Every release contains security, quality, and reliability updates in addition to the changes listed here.

| Month | Windows | Linux | Metrics | Highlights |
|---|---|---|---|---|
| [December 2026](#december-2026) | 1.48.0 | — | 2.2026.1116.1949 | Security hardening, configuration handling and event-collection reliability fixes |
| [November 2026](#november-2026) | 1.47.1 | 1.46.1 | 2.2026.1020.841 | Security updates, metrics configuration support, log-collection reliability and histogram fixes |
| [October 2026](#october-2026) | 1.46.1 | — | 2.2026.921.1606 | Custom-log ingestion fix, Delos Cloud support, security updates |
| [September 2026](#september-2026) | — | 1.45.0, 1.45.1 | 2.2026.807.1915, 2.2026.921.1606 | Guest-metric hotfix, log-data reliability fixes, protected-settings security fix |
| [Aug 2026](#aug-2026) | 1.45 | 1.44 | 2.2026.703.954 | Windows data-integrity and reliability fixes, Linux distribution support, OTLP metrics improvements |
| [July 2026](#july-2026) | 1.44 | 1.43 | 2.2026.617.1755 | CEF parsing improvements, CentOS 7 support removal, OpenSSL 3.6.3 |
| [June 2026](#june-2026) | — | 1.42 | — | Performance improvements, SUSE 16 support, CVE and memory leak fixes |
| [May 2026](#may-2026) | 1.43 | — | 2.2026.424.2329 | Installer crash fix, OpenSSL 3.6.2, security dependency updates |
| [April 2026](#april-2026) | 1.42 | 1.41 | — | **[Breaking change](#linux-breaking-change):** CEF/Syslog handling. OpenSSL 3.6.1, XPath parsing, performance enhancements |
| [February 2026](#february-2026) | 1.41.0 | 1.40.0 | — | Azure Batch support, memory leak fixes |
| [January 2026](#january-2026) | — | 1.39.0 | 2.2025.905.1550 | OpenTelemetry process counters, dimension truncation |
| [October 2025](#october-2025) | 1.39.0 | 1.38.0–1.38.1 | — | OpenTelemetry support, FIPS 140-3 |
| [September 2025](#september-2025) | 1.38.1 | 1.37.x | — | Third-party OTLP logs, Metrics Troubleshooter |
| [August 2025](#august-2025) | 1.37.0 | 1.36.1 | — | SELinux uninstall fix, aarch64 support |
| [June 2025](#june-2025) | 1.36 | 1.35.8–1.35.9 | — | SID to Username Resolution, Arc proxy |
| [May 2025](#may-2025) | 1.35.1 | 1.35.1–1.35.7 | — | Metrics Agent launch, JSON parsing |
| [March 2025](#march-2025) | 1.34.0 | 1.34.5 | — | Agent Settings refactoring, race condition fixes |
| [January 2025](#january-2025) | 1.32.0 | 1.33.4 | — | Disk quota tuning |
| [Older versions (Unsupported)](#older-versions-unsupported) |  


## December 2026

**Versions:** Windows 1.48.0

### Windows 1.48.0 (Rollout start date: Dec 2, 2026)

> [!IMPORTANT]
> This release skips custom log file patterns that contain a line break in the data collection rule (DCR). Remove any line breaks from those patterns before upgrading.

**Customer action:** Upgrade to Windows 1.48.0 when it becomes available in your region to receive these security updates and reliability fixes.

#### Security

- Updated the bundled OpenSSL package to 3.6.5.1 with Control Flow Guard enabled.
- Strengthened validation of custom-log file patterns in data collection rules (DCRs).

#### Improvements

- Updated Metrics Extension to 2.2026.1116.1949.

#### Fixes

- Fixed an issue where OpenTelemetry collection could stop after another DCR associated with the machine was added, updated, or removed.
- Fixed event loss when using client-side transformations.
- Fixed Windows Event Log collection gaps during subscription recovery.
- Updated the Windows installer to include components required for client-side transformations.

## November 2026

**Versions:** Windows 1.47.1, Linux 1.46.1

### Windows 1.47.1 (Rollout start date: Nov 5, 2026)

**Customer action:** Upgrade to Windows 1.47.1 when it becomes available in your region to receive these security updates and reliability fixes.

#### Security

- Updated bundled .NET components to address:
  - [CVE-2026-111497](https://www.cve.org/CVERecord?id=CVE-2026-111497): Buffer overflow in Brotli decompression.
  - [CVE-2026-84008](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-84008): .NET denial-of-service vulnerability.
- Updated the bundled OpenSSL library to 3.6.5.

#### Improvements

- Updated Metrics Extension to 2.2026.1020.841.
- Updated the bundled OpenTelemetry Collector to 1.20261019.180534, which includes OpenTelemetry Collector 0.163.0.

#### Fixes

- Fixed an issue where stale log-collection configuration could remain active after all data collection rule (DCR) associations were removed from a machine.
- Fixed a metrics-collection crash when the same metric was reported with conflicting histogram types. Conflicting datapoints are now discarded instead of crashing the metrics collector.

### Linux 1.46.1 (Rollout start date: Nov 16, 2026)

> [!IMPORTANT]
> This release tightens permissions on agent configuration and buffered-data directories. If custom tooling accesses these directories, review its access permissions before upgrading.

**Customer action:** Upgrade to Linux 1.46.1 when it becomes available in your region to receive these security updates and reliability fixes.

#### Security

- Updated bundled .NET components to address [CVE-2026-111497](https://github.com/dotnet/announcements/issues/494): Buffer overflow in Brotli decompression.
- Updated the bundled OpenTelemetry Collector to a version built with Go 1.27.3, addressing [CVE-2026-111943](https://pkg.go.dev/vuln/GO-2026-6809): Certificate validation involving untrusted intermediate certificates.
- Strengthened validation of extension settings and custom-log file patterns.

#### New features

- Added metric configuration support for Prometheus metrics and OpenTelemetry performance-counter metrics sent to Azure Monitor workspaces.

#### Improvements

- Updated Metrics Extension to 2.2026.1020.841.
- Updated the bundled OpenTelemetry Collector to 1.20261030.114814, which includes OpenTelemetry Collector 0.164.0.

#### Fixes

- Fixed custom text log collection stalls during log rotation and when many configured file paths don't exist.
- Fixed stale custom-log configuration remaining active after all data collection rule (DCR) associations are removed.
- Reduced duplicate log records after partial upload failures by retrying only the failed portions of an upload.
- Fixed a condition that could stall log uploads and avoided unnecessary reloads of unchanged collection configuration.
- Fixed an intermittent agent crash during shutdown.
- Fixed rejection of proxy URLs with a trailing slash.
- Fixed metrics-collection restart loops caused by leftover service configuration.
- Fixed false RPM package-integrity warnings for agent files legitimately changed during installation or operation.
- Fixed a metrics-collection crash when the same metric is reported with conflicting histogram types.

## October 2026

**Versions:** Windows 1.46.1

### Windows 1.46.1 (Rollout start date: Oct 2, 2026)

**Customer action:** Upgrade to Windows 1.46.1 to receive these changes, including the fix for unexpected spikes in custom-log ingestion volume.

#### Security

- Updated the OpenSSL library bundled with Metrics Extension to 3.6.4.
- Updated the bundled OpenTelemetry Collector to 1.20260911.163436, which includes OpenTelemetry Collector 0.160.0 and Go 1.27.1. This update addresses the following gRPC-Go vulnerabilities:
  - [CVE-2026-84445](https://www.cve.org/CVERecord?id=CVE-2026-84445): xDS server crash caused by missing request headers.
  - [CVE-2026-84303](https://www.cve.org/CVERecord?id=CVE-2026-84303): Authorization bypass through mixed-case headers in xDS.
  - [CVE-2026-84304](https://www.cve.org/CVERecord?id=CVE-2026-84304): Memory exhaustion from fragmented HTTP/2 data frames.
- Updated the bundled `System.Security.Cryptography.Xml` library to version 8.0.4, addressing [CVE-2026-47302](https://github.com/dotnet/announcements/issues/410), [CVE-2026-47304](https://github.com/dotnet/announcements/issues/412), [CVE-2026-50525](https://github.com/dotnet/announcements/issues/414), [CVE-2026-50527](https://github.com/dotnet/announcements/issues/416), and [CVE-2026-50648](https://github.com/dotnet/announcements/issues/419).

#### New features

- Added AMA support for Delos Cloud.

#### Improvements

- Updated Metrics Extension to 2.2026.921.1606.

#### Fixes

- Fixed an issue that could cause unexpected spikes in custom-log ingestion volume after an agent upgrade.

## September 2026

**Versions:** Linux 1.45.0, 1.45.1

### Linux 1.45.1 (Rollout start date: Sep 26, 2026)

**Customer action:** Upgrade to Linux 1.45.1 when it becomes available in your region, particularly if Linux 1.45.0 reports incorrect guest performance metrics.

#### Improvements

- Updated Metrics Extension to 2.2026.921.1606.
- Updated the bundled OpenTelemetry Collector to 1.20260911.163436, which includes OpenTelemetry Collector 0.160.0 and Go 1.27.1.

#### Fixes

- Fixed a regression in Linux 1.45.0 that could report extremely large, incorrect values for some guest performance metrics sent to Azure Monitor Metrics.

### Linux 1.45.0 (Rollout start date: Sep 5, 2026)

> [!IMPORTANT]
> Rollout of this version was paused on Sep 16, 2026. Linux 1.45.1 includes the fix for the guest performance metrics regression.

**Customer action:** Upgrade to Linux 1.45.1 when it becomes available in your region to receive these changes together with the guest performance metrics fix.

#### Security

- Fixed an issue that could expose decrypted protected settings in extension logs when settings decoding failed.

#### Improvements

- Updated Metrics Extension to 2.2026.807.1915.
- Updated the bundled OpenTelemetry Collector to 1.20260811.124908, which includes OpenTelemetry Collector 0.158.0 and Go 1.26.5.
- Updated AMA troubleshooter checks to recognize Ubuntu 26.04, AlmaLinux 10, and Oracle Linux 10 on x86_64 and Arm64, and SUSE Linux Enterprise Server 12 SP5 on x86_64.

#### Fixes

- Fixed log-data loss that could occur when large events produced oversized transformation batches.
- Fixed corruption of large integer values during log-data serialization.
- Fixed accumulation of zombie child processes that could affect agent reliability.
- Fixed a crash that could occur during agent shutdown.
- Fixed installation failures when the log-rotation configuration directory was missing.

## Aug 2026

**Versions:** Windows 1.45, Linux 1.44

### Windows 1.45 (Rollout start date: Aug 13, 2026)

**Customer action:** No configuration changes are required for existing deployments. Upgrade to Windows 1.45 to receive these changes.

#### Security

- Updated OpenSSL to 3.6.3.
- Updated Metrics Extension to 2.2026.703.954.

#### Improvements

- Improved on-disk buffering reliability by correcting Fluent Bit storage configuration.
- Reduced unnecessary token refresh activity.

#### Fixes

- Fixed crash conditions during early AMA service startup and logging initialization.

### Linux 1.44 (Rollout start date: Aug 10, 2026)

**Customer action:** No configuration changes are required for existing deployments. Upgrade to Linux 1.44 to receive these changes. The new OTLP port settings are optional.

#### Security

- Updated the bundled Metrics Extension security dependencies, including OpenSSL 3.6.3 and cURL 8.20.0.
- Updated the bundled OpenTelemetry Collector to 1.20260702.111930, which includes OpenTelemetry Collector 0.154.0 and Go 1.25.7. This update addresses:
  - [CVE-2025-68121](https://www.cve.org/CVERecord?id=CVE-2025-68121): Improper certificate validation during TLS session resumption.
  - [CVE-2025-61732](https://www.cve.org/CVERecord?id=CVE-2025-61732): Potential code injection through cgo documentation comments.

#### New features

- Added support for Azure Linux 4.
- Added support for Rocky Linux 10 on x86_64 and Arm64.
- Added support for overriding OTLP gRPC, HTTP, and Prometheus ingestion ports through [Data Collection Rule (DCR) agent settings](agent-settings.md).
- Added AKS workload identity authentication for custom OTLP metrics ingestion.
- Added Metrics Extension support for the GovSG sovereign cloud.

#### Improvements

- Updated Metrics Extension to 2.2026.703.954.
- Improved custom OTLP metrics ingestion by buffering metrics until configuration is available and adding ingestion counters for monitoring and troubleshooting.

#### Fixes

- Fixed a rare condition that could corrupt or lose transformed log data during forwarding.
- Fixed SELinux labeling so AMA logs rotate correctly on RHEL 10.2 and later, preventing uncontrolled log-file growth.
- Fixed syslog configuration regeneration and ensured the configured syslog port is reset when AMA is uninstalled.
- Fixed Metrics Extension policy settings not reverting correctly after configuration reload.
- Corrected metric type attributes when cumulative metrics are converted to delta metrics.


## July 2026

**Versions:** Windows 1.44, Linux 1.43

### Windows 

- Updated OpenSSL to 3.6.3.
- Updated Metrics Extension to version 2.2026.617.1755.
- Updated other internal libraries for security and reliability improvements.

### Linux

- Removed support for CentOS 7.
- Improved detection and parsing of CEF events when the `CEF:` marker appears after a long prefix, such as metadata added by relays or forwarders.
- Fixed installation failures caused by disk-space checks evaluating the wrong mounted volume. AMA now checks the volume containing each target directory.
- Fixed behavior to correctly interpret `"true"` string values in extension public settings as enabled.
- Fixed a crash that could occur when writing rows containing null string values to Log Analytics.

## June 2026

**Versions:** Linux 1.42

### Linux

- Improved performance in the agent-side filter and transformation path, including queue-depth-based backpressure, faster output dispatch, and a direct in-process failover path that avoids an extra msgpack/socket round-trip.
- Now checks the current service state before invoking `systemctl start` or `systemctl enable`, which avoids unnecessary calls during installation and upgrade.
- Added SUSE 16 compatibility. The `which` package dependency is relaxed from required to recommended so installation now succeeds on SUSE 16 systems.
- Updated Metrics Extension to 2.20260504.84237.
- Updated Azure OpenTelemetry Collector component to 1.20260401.153114.
- Addressed relevant security vulnerabilities (CVEs).
- Now honors `proxy.mode=none` when `https_proxy` is set in the environment.
- Fixed a memory leak in the cpprestsdk `zero_memory_deleter` path.

## May 2026

**Versions:** Windows 1.43

### Windows

- Fixed an AMA installer crash.
- Updated Metrics Extension to 2.2026.424.2329.
- Updated AMACA to 3.0.77.
- Updated OpenSSL to 3.6.2.1.

## April 2026

**Versions:** Windows 1.42, Linux 1.41

### Windows

- Updated OpenSSL used by AMA and ME to 3.6.1.
- Extension uninstall now correctly removes the data directory and associated registry entries.
- Added support for `parse.XmlPath` multistage transform to parse Windows Event XML data by using XPath queries.
- Significant performance enhancements for local filter event processing, including preallocated buffers, field name caching, faster UTC-to-string conversion, improved batch packing, and better pipe connectivity error handling.
- Fixed Fluent Bit regression for DHCP Log Collection (workaround for regression in 1.41).
- Fixed issue where local filter processing lost the complete event schema (field types and sizes) by capturing and reapplying original field metadata.
- Fixed DSMS certificate selection to pick the certificate with the latest NotBefore timestamp instead of using the first valid match.
- Removed verbose checksum mismatch logging to reduce log noise in the agent manager.
- Updated Metrics Extension (ME) to 2.2026.312.1653.

### Linux breaking change

Starting with Linux version 1.41, the generic Syslog parser no longer modifies the message body of Common Event Format (CEF)-over-syslog events that are routed to the **Syslog** table. If you collect CEF-over-syslog data on Linux, review the following details so that you can update your Log Analytics or Microsoft Sentinel queries accordingly.

- **Who:** Customers who ingest CEF-over-syslog events into the **Syslog** table on Linux. This change most commonly affects customers who use the [CEF Syslog AMA connector](/azure/sentinel/cef-syslog-ama-overview) to split a single stream into the `CommonSecurityLog` and `Syslog` tables and who collect from appliances that place the `CEF:` indicator in the message body rather than in the syslog tag.
- **What:** For events stored in the **Syslog** table, the `SyslogMessage` column now preserves the message exactly as it arrived on the wire, including the leading `CEF:` token. In version 1.40, the agent removed the leading `CEF:` token before storing the message. Data collected into the **`CommonSecurityLog`** table isn't affected, because CEF parsing still runs for that stream in both versions.
- **When:** You notice this change after you upgrade to Linux version 1.41, if an appliance sends CEF inside the syslog message body (rather than in the syslog tag or `APP-NAME`) and those events are written to the Syslog table.
- **Why:** In version 1.40, the generic Syslog parser scanned every syslog message for a `CEF:` token and rewrote the message body, regardless of the destination table. Version 1.41 removes this behavior from the generic parser and applies CEF-specific handling only when the destination is the CEF (`CommonSecurityLog`) stream. This change aligns with the syslog standards (RFC 3164 and RFC 5424), which treat the message body as free-form content that shouldn't be altered in transit. It also avoids modifying customer data unless CEF is the explicitly chosen destination.
- **How to mitigate:** If you rely on the version 1.40 behavior to filter CEF events out of the Syslog table, update your KQL transformation to check the message body in addition to the process name. For example: `| where ProcessName !contains "CEF" and SyslogMessage !contains "CEF:0"`.

The following example shows a CEF-over-syslog event as it arrives on the wire:

`<134>1 2026-01-15T10:00:00.000Z host01 Vendor Product 1001 - CEF:0|Vendor|Product|1.0|100|Login|3|src=10.0.0.1`

The resulting value in the `SyslogMessage` column of the Syslog table depends on the agent version:

- **Version 1.40:** `0|Vendor|Product|1.0|100|Login|3|src=10.0.0.1` — the leading `CEF:` token is removed.
- **Version 1.41:** `CEF:0|Vendor|Product|1.0|100|Login|3|src=10.0.0.1` — the message is preserved as received.

The `CommonSecurityLog` table is unaffected in both versions.

> [!NOTE]
> If an appliance sends a syslog header that isn't valid under RFC 3164 or RFC 5424 (for example, a malformed timestamp), version 1.41 might be unable to parse the header and stores the entire remainder as an opaque `SyslogMessage` value. This behavior is expected: the agent preserves the message as received rather than reshaping a noncompliant message.

### Linux ###
- Added FTD and FMC messages to CEF syslog stream.
- Fixed msgpack handling of nested JSON.
- Added syslog structured data handling for rsyslog configuration.
- Fixed `StringNCopy` for double-width Unicode characters (CJK, emoji).
- Allowed mdsdmgr to launch AMACA in non-systemd (for example, containerized) scenarios.
- Fixed user_events column mismatch issue causing incorrect data deserialization.
- Fixed sovereign cloud endpoints for Delos and GovSG.
- Fixed telegraf socket Metrics Extension issue.
- Fixed AMA install ID file path in package scripts.
- Fixed detection of MDSD_RUN_DIR in mdsdmgrctl commands.
- Updated MetricsExtension version to 2.20260312.165349.
- Updated AMACA version to 3.0.63.
- Updated azureotelcollector package versions to 1.20260226.225322.

## February 2026

**Versions:** Windows 1.41.0, Linux 1.40.0

### Windows

- Fixed memory and handle leak that caused AzLocal virtual machines degraded performance on Azlocal cluster.
- Enabled the association of a Data Collection Rule (DCR) to an Azure Batch pool. No remaining scenarios block AMA migration from the legacy agent (MMA). Uses resource tags (`AzBatchPoolResourceId0`, `AzBatchPoolResourceId1`) from IMDS metadata.
- Added new feature set entering preview. These features require special configuration that isn't available and don't affect existing functionality.
- Upgraded OpenSSL from version 3.5.2.1 to 3.6.0.

### Linux

- Fixed custom logs memory spike.
- Added thread name for user_events.
- Added Azure Batch support. Updated ME to 2.20260126.193210.
- Declared global variable for syslog and fluent ports. Performed Syslog/Fluent-bit port update if port changes and validated fluent and syslog port values.
- Decoded output string only if not already a string.
- Added Debian 13 support for x86_64 and aarch64, and added rsyslog install logic in agent.py.
- Slowed MetricsExtensions restart loop by adjusting restart limits.
- Updated fluent-bit to v4.2.1.

### Metrics

- Added default dimensions (process ID, executable name, command, owner) to OpenTelemetry process performance counters ingested to AMW.
- Added dimension truncating for AMW metrics to avoid dropping metrics with large dimensions (>1024 characters).

## January 2026

**Versions:** Linux 1.39.0, Metrics 2.2025.905.1550

### Linux

- Added new feature set entering preview. These features require special configuration that isn't available and don't affect existing functionality.

### Metrics

- Truncate metric dimensions larger than 1,024 characters.
- Add process metadata to OpenTelemetry process counters.
- Update AzureOTelCollector package version to 1.137.0.
- Add NOTICE file for AzureOTelCollector.exe.

## October 2025

**Versions:** Windows 1.39.0, Linux 1.38.0–1.38.1

### Windows

- Enabled OpenTelemetry support.
- Fixed timestamp issue in Windows Firewall Logs affecting log accuracy.
- Fixed custom log query issues.
- Properly reset AMA token refresh interval if there's failure to prevent authentication issues.
- Removed hardcoded package paths in National cloud projects.

### Linux

- Added support for AMA upload to Azure Data Explorer (ADX).
- Added DiskQuota enforcement to ensure disk usage is constrained.
- Added support for FIPS 140-3.
- Added support for Red Hat 10 and Red Hat 9 aarch64.
- Improved AMA version removal by cleaning up all files.
- Fixed lock on files that didn't exit with an error.
- Added DNS check for cloud ingestion endpoint and delay retry on failure to prevent unacceptable number of DNS queries when Custom Logs DCE not configured.
- Improved DCR Parsing and Troubleshooter.

## September 2025

**Versions:** Windows 1.38.1, Linux 1.37.x

### Windows

- Implemented periodic file notification triggering mechanism to resolve unexpected latency in processing Windows Firewall logs.
- Updated Log Analytics heartbeats to use WMI for OS name retrieval, providing more consistent OS information in monitoring data.
- Added efficient string handling with `string_view` implementation to improve performance in string operations.
- Corrected agent settings file path and improved blob path formatting to ensure proper configuration for AMA direct upload scenarios.
- Added bounds checking to prevent crashes when processing malformed W3C logs and improve stability.
- Implemented aggregated error logging in local filter component to provide aggregated counts rather than individual log events.

### Linux

- Added support for third-party OTLP logs.
- Added Metrics Troubleshooter.
- Skipped long or malformed rows while uploading data.
- Fixed multibyte Unicode character in data uploads.
- Fixed crash when calling control plane when resource group name contains Unicode characters.
- Fixed AMA third-party endpoints for new bleu regions.
- Fixed Python warning reported on SELinux systems.
- Fixed VM extension uninstall when multiple versions of Azure Monitor agent are found to gracefully uninstall them all.
- Improved error logging in VM extension install when multiple versions of Azure Monitor agent packages are found.
- Fixed bug that causes the agent to prematurely exit when creating a new client connection.
- Fixed infrequent bug that can cause a crash when uploading data.

## August 2025

**Versions:** Windows 1.37.0, Linux 1.36.1

### Windows

- Fixed timestamp issue in Windows Firewall Logs affecting log accuracy.
- Fixed token refresh reliability by resetting AMA token refresh interval. Added token expiration time logging for better troubleshooting.

### Linux

- Enabled aarch64 support for Linux custom logs (excludes alma8 and rocky8).
- Moved TeleGraf to version 1.24 for clear security scans.
- Reset AMA token refresh time interval if control plane failures occur.
- Significant fix for Ubuntu/Debian uninstall failures when SELinux is disabled.

## June 2025

**Versions:** Windows 1.36, Linux 1.35.8–1.35.9

### Windows

- SID to Username Resolution for Event Logs Agent Settings Refactoring, including improved agent settings cache handling for better performance.
- Microsoft Connection Service Logging Improvements.
- MetricsExtension Priority Management.
- Updated MetricsExtension Integration: Update version and startup parameters.

### Linux

- Change Arc proxy.bypass config to be processed correctly.
- Enable log rotate for AMA VM extension and dependent components logs.
- Always enable metrics service with AMA VM extension installation for faster metrics collection.
- Prevent semanage log spam in Oracle/RH while checking for TCP port configuration.
- Write type specific JSON to GIG LA in custom log collection scenario.

## May 2025

**Versions:** Windows 1.35.1, Linux 1.35.1–1.35.7

### Windows

- Launch Metrics Agent (ME) with lower priority.
- Fix JSON logs collection issue when an object field is named `log`.
- Fix multiline behavior for timestamp where the "M/D/YYYY HH:MM:SS AM/PM" timestamp. The timestamp is now parsed correctly.
- Upgrade that ensures all processes are terminated before shut down. It mitigates data loss during shutdown and boot.
- Add support for disconnected environment (ArcA).
- Fix missing DLL issue in Windows 2012.
- Enable Azure Monitor Custom Metric version 2.

### Linux

- Rocky Linux 8/9 aarch64 support.

## March 2025

**Versions:** Windows 1.34.0, Linux 1.34.5

### Windows

- Deployment started March 11, 2025.
- Use fallback API version only if AMCS doesn't provide the token endpoint.
- Report actual date and time values from the W3C logs when collecting IIS logs.
- Use noncached OS Name for Heartbeat.
- Compatibility with Dependency Agent for Client installation scenarios.
- Ignore extra newline character in custom logs collection.
- AMA: Bug fix to escape '&' in perf counters data source.

### Linux

- Deployment started March 28, 2025.
- Simplify AMA service and drop non-systemd support.
- Correct syslog-ng configuration that AMA wasn't using in RHEL distributions that caused syslog-ng start failures.
- Improve Arc environment detection, which resolves a hang on start.
- Resolve a race condition on access to timer objects by introducing a mutex to ensure thread safety.
- Improve performance by avoiding temporary heap allocations during data event upload.
- Resolve rpmverify errors on the AMA package caused by dynamic SSL changes.
- Resolve potential deadlock and thread exhaustion when Event Hubs information changes.
- Resolve customer data loss seen when shut down crashes. The fix ensures background tasks are complete before shutdown.
- Make DMI UUID checks more strict to avoid reading service UUIDs on RHEL systems.
- Correct the use of settings provided by Arc. Changed to initialize the proxy using either the MDSD_PROXY_MODE or MDSD_PROXY_ADDRESS environment variables.
- Ignore trailing newlines seen in custom logs for some scenarios.
- Made CPU optimization for uploads by using more efficient RapidJSON string overloads in the ODS upload path.
- Ensure AMA extension code doesn't use proxy for IMDS.
- Add object_id support for identifier-name in Managed Identity.
- Remove proxy config if customer removes proxy settings.
- Resolved an issue with Custom logs where new paths aren't correctly added.
- Fix semanage spam when SELinux is enabled in certain Oracle or Redhat distros.
- Fix for when AMA system services weren't updated properly.

## January 2025

**Versions:** Windows 1.32.0, Linux 1.33.4

### Windows

- Added the ability to tune the disk quota for the Windows agent. Customers can use the agent settings DCR to change the quota between 4,000MB and 1,000,000MB. The default is 10,000MB.

### Linux

- Added the ability to tune the disk quota for the Linux agent. Use the agent settings DCR to change the quota between 4,000 MB and 1,000,000 MB. The default is 10,000 MB.

## Older versions (Unsupported)

## November 2024

**Versions:** Windows 1.31.0

### Windows

- Update priorities for selection of ARC, AMA, and System Proxy. Some customers had difficulties with the default proxy selections.
- Populate SourceHostname column in Microsoft Sentinel's Windows Firewall Logs (ASimNetworkSessionLogs table).
- Resolve data latency issues for Microsoft Sentinel's DNS activity logs (ASimDnsActivityLogs table).
- Update Troubleshooter to version 1.6.37.
- Update Metric Extension to version 2.2024.930.1245.

## October 2024

**Versions:** Windows 1.30.0

### Windows

- AMA: Update AMA proxy settings to allow the Arc proxy to be bypassed.
- AMA: Custom Logs support Timestamp as delimiter (for MMA parity). You must deploy it by using a DCR template or through the CLI. UI support is coming in the December release.
- Enhance security for file operation when data folder contains redirection.
- Update MetricsExtension version to v2.2024.726.1005.

## September 2024

**Versions:** Linux 1.33.1

### Linux

- Support for Azure Linux 3, Ubuntu 24.04 LTS, and Amazon Linux 2023.
- Arm64 support for Azure Linux 3 and Ubuntu 24.04 LTS.
- Support timestamp-delimited Custom Text Logs for parity with OMS agent.
- Limit how frequently AMA writes its own log messages when the disk is full. This change fixes an error where logging that the disk is full makes the issue worse.
- Fix a crash that can occur when sending events to an unavailable Event Hubs.
- Reduce resource utilization when sending events to an unavailable Event Hubs.
- Fix for syslog-ng misconfiguration that caused syslog-ng service startup failure on rpm-based distros.
- Fix a crash that could occur when parsing syslog messages with a `.` character in the app/process name.
- Fix a Unicode parsing issue that could cause install failures on certain system locales.

## August 2024

**Versions:** Windows 1.29, Linux 1.32.6

### Windows

- Added columns to the SecurityEvent table: Keywords, Opcode, Correlation, ProcessId, ThreadId, EventRecordId.
- AMA: Support AMA Client Installer support for W365 Azure Virtual Desktop (AVD) tenants/partners.
- Fix for missing logs in the 'RenderedDescription' column.

### Linux

- Enable dynamic linking of OpenSSL 1.1 in all regions.
- Add Computer field to Custom Logs.
- Add Event Hubs upload support for Custom Logs.
- Improve reliability for upload task scheduling.
- Add support for SUSE15 SP5, and AWS 3 distributions.
- Fix direct upload to storage for perf counters when no other destination is configured. You don't see perf counters if storage was the only configured destination for perf counters, they wouldn't see perf counters in their blob or table.
- Update Fluent-Bit to version 3.0.7. This version fixes the issue with Fluent-Bit creating junk files in the root directory on process shutdown.
- Fix proxy for system-wide proxy using http(s)_proxy env var.
- Support for syslog hostnames that are up to 255 characters.
- Stop sending rows longer than 1 MB. It exceeds ingestion limits and destabilizes the agent. Now the row is gracefully dropped and a diagnostic message is written.
- Set max disk space used for rsyslog spooling to 1 GB. There was no limit before which could lead to high memory usage.
- Use random available TCP port when there's a port conflict with AMA port 28230 and 28330. It resolved issues where port 28230 and 28330 were already in uses by the customer that prevented data upload to Azure.
- Fix to AMACoreAgent crash in certain architectures affecting custom log collection.
- Structured data for rfc5424 messages were previously being dropped. This data is now prepended to the message field.

## June 2024

**Versions:** Windows 1.28.2

### Windows

- Fix encoding issues with Resource ID field.
- AMA: Support new ingestion endpoint for GovSG environment.
- Upgrade AzureSecurityPack version to 4.33.0.1.
- Upgrade Metrics Extension version to 2.2024.517.533.
- Upgrade Health Extension version to 2024.528.1.

## May 2024

**Versions:** Windows 1.27.0

### Windows

- Upgraded Fluent-bit version to 3.0.5. This fix resolves a security issue in Fluent-bit (NVD - CVE-2024-4323 nist.gov).
- Disabled Fluent-bit logging that caused disk exhaustion problems for some customers. An example error is Fluent-bit log with "[C:\projects\fluent-bit-2e87g\src\flb_scheduler.c:72 errno=0] No error" fills up the entire disk of the server.
- Fixed AMA extension getting stuck in deletion state on some VMs that use Arc. This fix improves reliability.
- Fixed AMA not using system proxy. This problem is a bug introduced in version 1.26.0. The problem results from a new feature that uses the Arc agent's proxy settings. When the system proxy is set as None, the proxy is broken in version 1.26.
- Fixed Windows Firewall Logs log file rollover problems.

## April 2024

**Versions:** Windows 1.26.0, Linux 1.31.1

### Windows

- In preparation for the May 17 public preview of Firewall Logs, the agent completed the addition of a profile filter for Domain, Public, and Private Logs.
- AMA running on an Arc enabled server defaults to using the Arc proxy settings if available.
- The AMA VM extension proxy settings override the Arc defaults.
- Bug fix in MSI installer: Symptom - If there are spaces in the Fluent-bit config path, AMA wasn't recognizing the path properly. AMA now adds quotes to configuration path in Fluent-bit.
- Bug fix for Container Insights: Symptom - custom resource ID weren't being honored.
- Security fix: skip the deletion of files and directory whose path contains a redirection (via Junction point, Hard links, Mount point, OB Symlinks, and other similar paths).
- Updating MetricExtension package to 2.2024.328.1744.

### Linux

- AMA 1.30 is now available in Arc.
- New distribution support for Debian 12 and RHEL CIS L2.
- Fix for mdsd version 1.30.3 in persistence mode, which converted positive integers to float/double values ("3.0", "4.0") to type ulong, which broke Azure stream analytics.

## March 2024

**Versions:** Windows 1.25.0, Linux 1.31.0

> [!WARNING]
> **Known Issue:** A change in 1.25.0 to the encoding of resource IDs in the request headers to the ingestion endpoint disrupts SQL ATP. It causes failures in alert notifications to the Microsoft Detection Center (MDC) and potentially affects billing events. The symptom is that you don't see expected alerts related to SQL security threats. 1.25.0 isn't released to all data centers and it wasn't identified for auto update in any data center. Customers that upgrade to 1.25.0 should roll back to 1.24.0.

### Windows

- **Breaking Change from Public Preview to GA** Due to customer feedback, automatic parsing of JSON into column in your custom table in Log Analytic was added. You must take action to migrate your JSON DCR created before this release to prevent data loss. This fix is the last before the release of the JSON Log type in Public Preview.
- Fix AMA when resource ID contains non-ASCII chars, which is common when using some languages other than English. Errors follow this pattern: … [HealthServiceCommon] [] [Error] … WinHttpAddRequestHeaders x-ms-AzureResourceId: /subscriptions/{your subscription #} /resourceGroups/???????/providers/ … PostDataItems" failed with code 87(ERROR_INVALID_PARAMETER).

### Linux

- The AMA agent now supports Debian 12 and RHEL9 CIS L2 distribution.

## February 2024

**Versions:** Windows 1.24.0, Linux 1.30.3–1.30.2

> [!WARNING]
> **Known Issue - Arm64:** Occasional crash during startup in Arm64 VMs. The fix is in 1.30.3.

### Windows

- Fixed memory leak in Internet Information Service (IIS) log collection.
- Fixed JSON parsing with Unicode characters for some ingestion endpoints.
- Allowed client installer to run on Azure Virtual Desktop (AVD) DevBox partner.
- Enabled Transport Layer Security (TLS) 1.3 on supported Windows versions.
- Updated MetricsExtension package to 2.2024.202.2043.

### Linux

**Features**

- Added EventTime to syslog for parity with OMS agent.
- Added more Common Event Format (CEF) format support.
- Added CPU quotas for Azure Monitor Agent (AMA).

**Fixes**

- Handled truncation of large messages in syslog due to Transmission Control Protocol (TCP) framing issue.
- Set NO_PROXY for Instance Metadata Service (IMDS) endpoint in AMA Python wrapper.
- Fixed a crash in syslog parsing.
- Added reasonable limits for metadata retries from IMDS.
- No longer reset /var/log/azure folder permissions.

## January 2024

**Versions:** Windows 1.23.0, Linux 1.29.5–1.29.6

> [!WARNING]
> **Known Issue - Linux Arc:** 1.29.5 doesn't install on Arc-enabled servers because the agent extension code size exceeds the deployment limit set by Arc. **This issue is fixed in 1.29.6**.

### Windows

- Added support for Transport Layer Security (TLS) 1.3.
- Reverted a change that enabled multiple IIS subscriptions to use the same filter. The feature is redeployed once the memory leak is fixed.
- Improved Event Trace for Windows (ETW) event throughput rate.

### Linux

- Fixed error messages logged to `mdsd.warn` instead of `mdsd.err` in version 1.29.4. Likely error messages: "Exception while uploading to Gig-LA: ...", "Exception while uploading to ODS: ...", "Failed to upload to ODS: ...".
- Reduced noise generated by AMAs' use of `semanage` when SELinux is enabled.
- Handled time parsing in syslog to handle Daylight Savings Time (DST) and leap day.

## December 2023

**Versions:** Windows 1.22.0, Linux 1.29.4

> [!WARNING]
> **Known Issues:**
> - 1.29.4 doesn't install on Arc-enabled servers because the agent extension code size exceeds the deployment limit set by Arc. Fix is coming in 1.29.6.
> - Multiple IIS subscriptions cause a memory leak. Feature reverted in 1.23.0.

### Windows

- Prevent CPU spikes by not using a bookmark when resetting an Event Log subscription.
- Add missing Fluent Bit executable to AMA client setup for Custom Log support.
- Update to latest AzureCredentialsManagementService and DsmsCredentialsManagement packages.
- Update ME to v2.2023.1027.1417.

### Linux

- Support for TLS v1.3.
- Support for nopri in Syslog.
- Ability to set disk quota from Data Collection Rule (DCR) Agent Settings.
- Add Arm64 Ubuntu 22 support.

**Fixes**

**Syslog:**

- Parse syslog Palo Alto CEF with multiple space characters following the hostname.
- Fix an issue with incorrectly parsing messages containing two '\n' chars in a row.
- Improved support for non-RFC compliant devices.
- Support Infoblox device messages containing both hostname and IP headers.

**General:**

- Fix AMA crash in Red Hat Enterprise Linux (RHEL) 7.2.
- Remove dependency on "which" command.
- Fix port conflicts due to AMA using 13000.
- Reliability and performance improvements.

## October 2023

**Versions:** Windows 1.21.0, Linux 1.28.11

### Windows

- Minimize CPU spikes when resetting an Event Log subscription.
- Enable multiple IIS subscriptions to use same filter.
- Clean up files and folders for inactive tenants in multitenant mode.
- AMA installer doesn't install unnecessary certs.
- AMA emits Telemetry table locally.
- Update Metric Extension to v2.2023.721.1630.
- Update AzureSecurityPack to v4.29.0.4.
- Update AzureWatson to v1.0.99.

### Linux

- Add support for Process metrics counters for Log Analytics upload and Azure Monitor Metrics.
- Use rsyslog omfwd TCP for improved syslog reliability.
- Support Palo Alto CEF logs where hostname is followed by two spaces.
- Bug and reliability improvements.

## September 2023

**Versions:** Windows 1.20.0

### Windows

- Fix issue with high CPU usage due to excessive Windows Event Logs subscription reset.
- Reduce Fluent Bit resource usage by limiting tracked files older than three days and limiting logging to errors only.
- Fix race condition where resource_id is unavailable when agent is restarted.
- Fix race condition when vm-extension provision agent (also known as GuestAgent) is issuing a disable-vm-extension command to AMA.
- Update MetricExtension version to 2.2023.721.1630.
- Update Troubleshooter to v1.5.14.

## August 2023

**Versions:** Windows 1.19.0

### Windows

- AMA: Allow prefixes in the tag names to handle regression.
- Update package version for AzSecPack 4.28 release.

## July 2023

**Versions:** Windows 1.18.0

### Windows

- Fix crash when Event Log subscription callback throws errors.
- Update MetricExtension to 2.2023.609.2051.

## June 2023

**Versions:** Windows 1.17.0, Linux 1.27.4

### Windows

- Added a new `FilePath` column to the custom logs table. You must manually add this column to your custom table.
- Added a configuration setting to disable the custom IMDS endpoint in the `Tenant.json` file.
- Signed Fluent Bit binaries with the Microsoft customer Code Sign certificate.
- Minimized the number of retries on calls to refresh tokens.
- Prevented overwriting the resource ID with an empty string.
- Updated AzSecPack to version 4.27.
- Updated AzureProfiler and AzurePerfCollector to version 1.0.0.990.
- Updated MetricsExtension to version 2.2023.513.10.
- Updated Troubleshooter to version 1.5.0.

### Linux

- To identify forwarder or collector machine, add a new column `CollectorHostName` to the syslog table.
- Link OpenSSL dynamically.

**Fixes**

- Allow uploads soon after AMA startup.
- To avoid thread pool scheduling problems, run LocalSink Garbage Collector on a dedicated thread.
- Fix upgrade restart of disabled services.
- Handle Linux Hardening where sudo on root is blocked.
- CEF processing fixes for noncompliant Request For Comment (RFC) 5,424 logs.
- Adaptive Security Appliance (ASA) tenant can fail to start up due to config-cache directory permissions.
- Fix auth proxy in AMA.
- Fix to remove null characters in agentlauncher.log after log rotation.
- Fix for authenticated proxy (1.27.3).
- Fix regression in Virtual Machine (VM) Insights (1.27.4).

## May 2023

**Versions:** Windows 1.16.0.0, Linux 1.26.2–1.26.5

### Windows

- Enable Large Event support for all regions.
- Update to TroubleShooter 1.4.0.
- Fixed problem when Event Log subscription became invalid and wouldn't resubscribe.
- AMA: Fixed problem with Large Event sending too large data. Also affecting Custom Log.

### Linux

- Support for CIS and SELinux [hardening](./agents-overview.md).
- Include Ubuntu 22.04 (Jammy Jellyfish) in azure-mdsd package publishing.
- Move storage SDK patch to build container.
- Add system Telegraf counters to AMA.
- Drop msgpack and syslog data if not configured in active configuration.
- Limit the events sent to Public ingestion pipeline.

**Fixes**

- Fix mdsd crash in init when in persistent mode.
- To avoid a race condition, remove FdClosers from ProtocolListeners.
- Fix sed regex special character escaping issue in rpm macro for CentOS 7.3 (Maipo).
- Fix latency and future timestamp issue.
- Install AMA syslog configs only if customer is opted in for syslog in DCR.
- Fix heartbeat time check.
- Skip unnecessary cleanup in fatal signal handler.
- Fix case where fast-forwarding might cause intervals to be skipped.
- Fix comma separated custom log paths with fluent.
- Fix to prevent events folder growing too large and filling the disk.
- Hotfix (1.26.3) for Syslog.

## April 2023

**Versions:** Windows 1.15.0

### Windows

- AMA: Enable large event support based on region.
- AMA: Upgrade to Fluent Bit version 2.0.9.
- Update Troubleshooter to 1.3.1.
- Update ME version to 2.2023.331.1521.
- Update package version for AzSecPack 4.26 release.

## March 2023

**Versions:** Windows 1.14.0.0

### Windows

- Improve text file collection to handle high-rate logging and continuous tailing of longer lines.
- Fix VM Insights for collecting metrics from non-English OS.

## February 2023

**Versions:** Windows 1.13.1, Linux 1.25.2

> [!NOTE]
> Linux version 1.25.2 was originally released as a hotfix for 1.25.1 to resolve potential data loss caused by "Bad file descriptor" errors in the mdsd error log. **It was later found to have its own issues and is listed in [Important notes](#important-notes) as a version to avoid.** Upgrade to a later supported Linux version instead.

### Windows

- Improve reliability in Fluent Bit buffering to handle larger text files.

### Linux

- Fixed potential data loss due to "Bad file descriptor" errors seen in the mdsd error log with previous version.

## January 2023

**Versions:** Windows 1.12.0, Linux 1.25.1

### Windows

- Fixed issue related to incorrect *EventLevel* and *Task* values for Log Analytics *Event* table, to match Windows Event Viewer values.
- Added missing columns for IIS logs - *TimeGenerated, Time, Date, Computer, SourceSystem, AMA, W3SVC, SiteName*.
- Reliability improvements for metrics collection.
- Fixed machine restart issues on for Arc-enabled servers related to repeated calls to HIMDS service.

### Linux

- Support for RHEL 9 and Amazon Linux 2.
- Update to OpenSSL 1.1.1s and require TLS 1.2 or higher.
- Performance improvements.
- Improvements in garbage collection for persisted disk cache and better handling of corrupted cache files.

**Fixes**

- Set agent service memory limit for CentOS and RedHat 7 distros. Resolved MemoryMax parsing error.
- Fixed modifying rsyslog system-wide log format caused by installer on RedHat and CentOS 7.3.
- Fixed permissions to config directory.
- Installation reliability improvements.
- Fixed permissions on default file so rpm verification doesn't fail.
- Added traceFlags setting to enable trace logs for agent.

## November–December 2022

**Versions:** Windows 1.11.0

### Windows

- Support for air-gapped clouds added for [Windows Microsoft Standard Installer (MSI) installer for clients](./azure-monitor-agent-windows-client.md).
- Reliability improvements for using AMA with Custom Metrics destination.
- Performance and internal logging improvements.

## October 2022

**Versions:** Windows 1.10.0.0, Linux 1.24.2

### Windows

- Support for proxy environment variables.

### Linux

- Support for proxy environment variables.

## September 2022

**Versions:** Windows 1.9.0

### Windows

- Reliability improvements.

## August 2022

**Versions:** Windows 1.8.0, Linux 1.22.2

### Windows

- Extended lookback time to 72 hours.

### Linux

- Extended lookback time to 72 hours.

## July 2022

**Versions:** Windows 1.7.0

### Windows

- Sentinel timestamp fix.

## June 2022

**Versions:** Windows 1.6.0

### Windows

- User assigned identity fixes.

## May 2022

**Versions:** Windows 1.5.0.0, Linux 1.21.0

### Windows

- Debian 11 support.

### Linux

- Debian 11 support.

## April 2022

**Versions:** Windows 1.4.1, Linux 1.19.3

### Windows

- Private IP in Heartbeat.

### Linux

- Private IP in Heartbeat.

## March 2022

**Versions:** Windows 1.3.0, Linux 1.17.5.0

### Windows

- XML format and timestamp fixes.

### Linux

- XML format and timestamp fixes.

## February 2022

**Versions:** Windows 1.2.0, Linux 1.15.3

### Windows

- AMA Client installer fixes.

### Linux

- AMA Client installer fixes.

## January 2022

**Versions:** Windows 1.1.5.1, Linux 1.15.2.0

### Windows

- Syslog RFC compliance.

### Linux

- Syslog RFC compliance.

## December 2021

**Versions:** Windows 1.1.4, Linux 1.14.7.0

### Windows

- Arc-enabled server fixes.

### Linux

- Arc-enabled server fixes.

## September 2021

**Versions:** Windows 1.1.3.2, Linux 1.12.2.0

### Windows

- Data loss fix.

### Linux

- Data loss fix.

## August 2021

**Versions:** Windows 1.1.2.0, Linux 1.10.9.0

### Windows

- Metrics-only destination support.

### Linux

- Metrics-only destination support.

## July 2021

**Versions:** Windows 1.1.1, Linux 1.10.5.0

### Windows

- Support for direct proxies.
- Support for Log Analytics gateway.

### Linux

- Support for direct proxies.
- Support for Log Analytics gateway.

For more information, see [Azure Monitor Agent DCRs support direct proxies and Log Analytics gateway](https://azure.microsoft.com/updates/general-availability-azure-monitor-agent-and-data-collection-rules-now-support-direct-proxies-and-log-analytics-gateway/).

## June 2021

**Versions:** Windows 1.0.12, Linux 1.9.1.0

### Windows

- General availability announced.
- All features except metrics destination are now generally available.
- Production quality, security, and compliance.
- Availability in all public regions.
- Performance and scale improvements for higher EPS.

### Linux

- General availability announced.
- All features except metrics destination are now generally available.
- Production quality, security, and compliance.
- Availability in all public regions.
- Performance and scale improvements for higher EPS.

For more information, see [Azure Monitor Agent DCRs are generally available](https://azure.microsoft.com/updates/azure-monitor-agent-and-data-collection-rules-now-generally-available/).

## Important notes

> [!WARNING]
> **Versions to avoid:**
> - Don't use AMA Linux versions v1.10.7, v1.15.1, v1.25.2.
> - Don't use AMA Windows versions v1.1.3.1, v1.1.5.0.
> 
> Use the hotfix versions instead.

> [!NOTE]
> **Known issues in specific versions:**
> - **v1.1.3.2 and v1.12.2.0:** No data collected from Linux Arc-enabled servers.
> - **v1.29.4:** Linux performance counters data stops flowing on restarting or rebooting machines.

## Next steps

- [Install and manage the extension](./azure-monitor-agent-manage.md).
- [Create a data collection rule](../vm/data-collection.md) to collect data from the agent and send it to Azure Monitor.
