---
ms.service: azure
ms.topic: include
ms.date: 12/02/2026
author: kanika1894
ms.author: kapasrij
ms.custom: HighAvailability Azure DocumentDB
  
# NOTE:  This content is automatically generated using API calls to Azure. Any edits made on these files will be overwritten in the next run of the script. 
  
---
  
## Azure DocumentDB  
  
<!--c61682db-575b-4cc4-b248-f175d075e008_begin-->

#### Consider enabling high availability for your Azure DocumentDB cluster  
  
High availability is disabled on this eligible primary cluster. If your workload needs in-region resilience, consider enabling high availability (HA) to add standby shards. HA adds cost and doesn't replace cross-region disaster recovery.  
  
**Potential benefits**: Reduce exposure to shard or zone failures  

**Impact:** High
  
For more information, see [High availability in Azure DocumentDB](/azure/documentdb/high-availability)  

ResourceType: microsoft.documentdb/mongoclusters  
Recommendation ID: c61682db-575b-4cc4-b248-f175d075e008  

<!--c61682db-575b-4cc4-b248-f175d075e008_end-->

<!--0faa9240-3452-4b6d-822a-7edff58836c6_begin-->

#### Review cross-region disaster recovery options  
  
No replica is listed for this primary cluster in Azure Resource Graph. If you need regional recovery, verify tier, storage, and feature compatibility before you create a replica. Replication adds cost, and an unplanned promotion can lose unreplicated writes.  
  
**Potential benefits**: Plan recovery from a regional outage  

**Impact:** High
  
For more information, see [Cross-region replication best practices for Azure DocumentDB](/azure/documentdb/cross-region-replication)  

ResourceType: microsoft.documentdb/mongoclusters  
Recommendation ID: 0faa9240-3452-4b6d-822a-7edff58836c6  

<!--0faa9240-3452-4b6d-822a-7edff58836c6_end-->

<!--articleBody-->
