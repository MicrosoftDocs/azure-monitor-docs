---
ms.service: azure
ms.topic: include
ms.date: 05/26/2026
author: kanika1894
ms.author: kapasrij
ms.custom: HighAvailability Azure Database for PostgreSQL
  
# NOTE:  This content is automatically generated using API calls to Azure. Any edits made on these files will be overwritten in the next run of the script. 
  
---
  
## Azure Database for PostgreSQL

<!--5295ed8a-f7a1-48d3-b4a9-e5e472cf1685_begin-->

#### Configure geo redundant backup storage  
  
Configure GRS to ensure that your database meets its availability and durability targets even in the face of failures or disasters.  
  
**Potential benefits**: Ensures recovery from regional failure or disaster.  

**Impact:** Medium
  
For more information, see [Backup and restore - Azure Database for PostgreSQL](https://aka.ms/PGGeoBackup)  

ResourceType: microsoft.dbforpostgresql/flexibleservers  
Recommendation ID: 5295ed8a-f7a1-48d3-b4a9-e5e472cf1685  
Subcategory: DisasterRecovery

<!--5295ed8a-f7a1-48d3-b4a9-e5e472cf1685_end-->

<!--7d2149f5-94f7-458d-8171-92cf66832cb2_begin-->

#### Create a read replica from the Azure Database for PostgreSQL flexible server  
  
Create a cross region read replica to protect the database from regional failures. A read replica is a read-only replica that asynchronously updates from an Azure Database for PostgreSQL flexible server instance using physical replication technology. A read replica lags the primary server.  
  
**Potential benefits**: Recover from a regional failure, disaster, or both.  

**Impact:** High
  
For more information, see [Geo-disaster recovery](/azure/postgresql/flexible-server/concepts-geo-disaster-recovery)  

ResourceType: microsoft.dbforpostgresql/flexibleservers  
Recommendation ID: 7d2149f5-94f7-458d-8171-92cf66832cb2  
Subcategory: DisasterRecovery

<!--7d2149f5-94f7-458d-8171-92cf66832cb2_end-->

<!--80b4e93c-4500-4fbd-bd6f-3ec245f72be9_begin-->

#### Enable high availability with zone redundancy  
  
Enable high availability with zone redundancy on flexible server instances to deploy a standby replica in a different zone, offering automatic failover capability for improved reliability and disaster recovery.  
  
**Potential benefits**: Enhanced uptime and data protection  

**Impact:** High
  
For more information, see [Reliability and high availability in PostgreSQL - Flexible Server - Azure Database for PostgreSQL - Flexible Server](https://aka.ms/learnmore_dbforpostgresql_flexibleservers)  

ResourceType: microsoft.dbforpostgresql/flexibleservers  
Recommendation ID: 80b4e93c-4500-4fbd-bd6f-3ec245f72be9  
Subcategory: HighAvailability

<!--80b4e93c-4500-4fbd-bd6f-3ec245f72be9_end-->

<!--d1f667d3-b945-4c67-98e2-84a1df2c30ca_begin-->

#### Turn on vaulted backup for PostgreSQL flexible server and elastic cluster  
  
Turn on vaulted backup for PostgreSQL to keep an isolated, immutable copy of your data, protected from accidental deletion, corruption, and ransomware. It also enables long-term retention and reliable recovery, so you can restore data even when the production copy is compromised or unavailable.  
  
**Potential benefits**: Protect data from accidental or malicious deletion.  

**Impact:** Medium
  
For more information, see [About Azure Database for PostgreSQL Flexible server backup - Azure Backup](/azure/backup/backup-azure-database-postgresql-flex-overview)  

ResourceType: microsoft.dbforpostgresql/flexibleservers  
Recommendation ID: d1f667d3-b945-4c67-98e2-84a1df2c30ca  
Subcategory: DisasterRecovery

<!--d1f667d3-b945-4c67-98e2-84a1df2c30ca_end-->

<!--2de25da6-5d44-4c0d-8a37-b61f8a65babe_begin-->

#### Review the server for storage auto grow  
  
The server has utilized 80 percent of the storage and storage auto growth isn't enabled. Storage auto grow can help ensure that your server always has enough free space available and doesn't become read-only.  
  
**Potential benefits**: Storage autogrow  ensures your server has enough free space  

**Impact:** High
  
For more information, see [Storage options - Azure Database for PostgreSQL](/azure/postgresql/flexible-server/concepts-storage#storage-autogrow-premium-ssd)  

ResourceType: microsoft.dbforpostgresql/flexibleservers  
Recommendation ID: 2de25da6-5d44-4c0d-8a37-b61f8a65babe  

<!--2de25da6-5d44-4c0d-8a37-b61f8a65babe_end-->

<!--bbce2e96-97d6-406e-bb16-07fda2759879_begin-->

#### Migrate to Azure Database for PostgreSQL Elastic Cluster  
  
Azure Cosmos DB for PostgreSQL is retiring. Migrate to Azure Database for PostgreSQL Elastic Cluster.  
  
**Potential benefits**: Avoid service disruption  

**Impact:** Medium
  
For more information, see [Azure updates](https://azure.microsoft.com/updates/?id=556085)  

ResourceType: microsoft.dbforpostgresql/servergroupsv2  
Recommendation ID: bbce2e96-97d6-406e-bb16-07fda2759879  

<!--bbce2e96-97d6-406e-bb16-07fda2759879_end-->

<!--aeab15f5-b474-46f5-892e-8d60f874d769_begin-->

#### Azure Database for PostgreSQL Single Server is retiring.
  
Use the migration tool to migrate to Azure Database for PostgreSQL Flexible Server.
  
**Potential benefits**: Avoid potential disruptions and use new capabilities.

**Impact:** High
  
For more information, see [Azure updates](https://azure.microsoft.com/updates?id=azure-database-for-postgresql-single-server-will-be-retired-migrate-to-flexible-server-by-28-march-2025)  

ResourceType: microsoft.dbforpostgresql/servers  
Recommendation ID: aeab15f5-b474-46f5-892e-8d60f874d769  

<!--aeab15f5-b474-46f5-892e-8d60f874d769_end-->

<!--49b73d1f-caf4-47ca-899e-5214af89827c_begin-->

#### PostgreSQL 11 on Azure Database for PostgreSQL flexible server instances is retiring  
  
Upgrade Azure Database for PostgreSQL flexible server instances to PostgreSQL version 13 or later.  
  
**Potential benefits**: Avoid potential disruptions  

**Impact:** High
  
For more information, see [Version Policy - Azure Database for PostgreSQL](/azure/postgresql/flexible-server/concepts-version-policy#postgresql-11-support)  

ResourceType: microsoft.dbforpostgresql/flexibleservers  
Recommendation ID: 49b73d1f-caf4-47ca-899e-5214af89827c  

<!--49b73d1f-caf4-47ca-899e-5214af89827c_end-->

<!--articleBody-->
