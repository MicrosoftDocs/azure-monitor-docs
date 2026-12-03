---
ms.service: azure
ms.topic: include
ms.date: 05/26/2026
author: kanika1894
ms.author: kapasrij
ms.custom: OperationalExcellence Azure NetApp Files
  
# NOTE:  This content is automatically generated using API calls to Azure. Any edits made on these files will be overwritten in the next run of the script. 
  
---
  
## Azure NetApp Files  
  
<!--d35fd191-4fa0-4949-8517-50750bd9672e_begin-->

#### Configure standard networking for the Azure NetApp Files volume  
  
Convert the basic volume to standard with no downtime. The setting allows higher IP limits and standard virtual network features, such as network security groups and routes defined by user on delegated subnets.  
  
**Potential benefits**: Improve network routing.  

**Impact:** Medium
  
For more information, see [Configure network features for an Azure NetApp Files volume](/azure/azure-netapp-files/configure-network-features#edit-network-features-option-for-existing-volumes)  

ResourceType: microsoft.netapp/netappaccounts  
Recommendation ID: d35fd191-4fa0-4949-8517-50750bd9672e  

<!--d35fd191-4fa0-4949-8517-50750bd9672e_end-->

<!--f1a7425d-69fa-463e-a2b0-f1d37cb995cf_begin-->

#### Backup Vault Migration  
  
All backups in the volume need to be migrated to Backup Vault. This recommendation automatically disappears 24 hours after all volumes in your subscription are migrated.  
  
**Potential benefits**: Helps in managing Backups better  

**Impact:** Medium
  
For more information, see [Manage backup policies for Azure NetApp Files](https://aka.ms/anfdocs-backup)  

ResourceType: microsoft.netapp/netappaccounts  
Recommendation ID: f1a7425d-69fa-463e-a2b0-f1d37cb995cf  

<!--f1a7425d-69fa-463e-a2b0-f1d37cb995cf_end-->

<!--464a7366-ddae-4d74-9187-386bfc45e4f5_begin-->

#### Avoid mounting issue by specifying NFSv4.1 mount options  
  
To avoid any issues with clients mounting NFSv4.2 and to comply with supportability, ensure the NFSv4.1 version is specified in mount options or the client’s NFS client configuration is set to cap the NFS version at NFSv4.1.  
  
**Potential benefits**: Avoid Mounting Issues  

**Impact:** Medium
  
For more information, see [NFS FAQs for Azure NetApp Files](/azure/azure-netapp-files/faq-nfs#does-azure-netapp-files-officially-support-nfsv42)  

ResourceType: microsoft.netapp/netappaccounts/capacitypools/volumes  
Recommendation ID: 464a7366-ddae-4d74-9187-386bfc45e4f5  

<!--464a7366-ddae-4d74-9187-386bfc45e4f5_end-->

<!--db4ccef4-d6aa-40a8-8d3c-b42ffc20a9a0_begin-->

#### Configure the network topology and the domain controllers  
  
Configure the network topology and the domain controller to match the requirements of Azure NetApp Files. The platform detected that the domain controller configured in the Azure NetApp Files Active Directory Connector isn't available and results in application disruption.  
  
**Potential benefits**: Normalized access to volume.  

**Impact:** Medium
  
For more information, see [Understand guidelines for Active Directory Domain Services site design and planning](/azure/azure-netapp-files/understand-guidelines-active-directory-domain-service-site#ad-ds-requirements)  

ResourceType: microsoft.netapp/netappaccounts/capacitypools/volumes  
Recommendation ID: db4ccef4-d6aa-40a8-8d3c-b42ffc20a9a0  

<!--db4ccef4-d6aa-40a8-8d3c-b42ffc20a9a0_end-->

<!--95c1a2fb-ee2f-40bf-b3b4-ee8fc3fd94dd_begin-->

#### Avoid volume availability issues with Azure NetApp Files  
  
Avoid volume availability issues by specifying your preference for the volume. Contact your Account Representative with your desired volume's state.  
  
**Potential benefits**: Sustained Volume Availability  

**Impact:** High
  
For more information, see [Service levels for Azure NetApp Files](/azure/azure-netapp-files/azure-netapp-files-service-levels)  

ResourceType: microsoft.netapp/netappaccounts/capacitypools/volumes  
Recommendation ID: 95c1a2fb-ee2f-40bf-b3b4-ee8fc3fd94dd  

<!--95c1a2fb-ee2f-40bf-b3b4-ee8fc3fd94dd_end-->

<!--36851155-3579-47fc-afc6-8334fe9eb26a_begin-->

#### Azure NetApp Files SDK Upgrade Recommendation  
  
Upgrade to the latest Azure NetApp Files SDK version to begin using new capabilities and improvements.  
  
**Potential benefits**: Compatibility with latest API  

**Impact:** Medium
  
For more information, see [What's new in Azure NetApp Files](/azure/azure-netapp-files/whats-new)  

ResourceType: microsoft.netapp/netappaccounts/capacitypools/volumes  
Recommendation ID: 36851155-3579-47fc-afc6-8334fe9eb26a  

<!--36851155-3579-47fc-afc6-8334fe9eb26a_end-->

<!--5a81adcd-918b-43c2-a9d0-f1fd9f94e1ba_begin-->

#### Azure NetApp Files end of support for RC4 defaults to AES256 encryption
  
Azure NetApp Files supports only AES encryption for Active Directory authentication. This support applies to SMB, dual-protocol, and NFSv4.1 Kerberos scenarios that use an Active Directory connection.  RC4 encryption isn't supported.  AES-256 and AES-128 are supported, with AES-256 recommended.
  
**Potential benefits**: Improved encryption

**Impact:** High
  
For more information, see [Understand AES in Azure NetApp Files](/azure/azure-netapp-files/understand-advanced-encryption-standard)  

ResourceType: microsoft.netapp/netappaccounts/capacitypools/volumes  
Recommendation ID: 5a81adcd-918b-43c2-a9d0-f1fd9f94e1ba  

<!--5a81adcd-918b-43c2-a9d0-f1fd9f94e1ba_end-->

<!--6119884c-ce77-403d-ae24-9761e6d0cbfe_begin-->

#### Upgrade Azure NetApp Files API and SDK to maintain compatibility and support  
  
Azure NetApp Files API and SDK consumers: In API version 2026-07-01, PATCH for NetApp accounts uses dedicated update models, not full resource models. Update your request bodies to send only writable fields for simpler updates and fewer validation errors.  
  
**Potential benefits**: Improve API compatibility with Azure NetApp Files updates  

**Impact:** Medium
  
For more information, see [Azure NetApp Files API 2026-07-01 PATCH model changes](/azure/azure-netapp-files/api-2026-07-01-update)  

ResourceType: microsoft.netappfiles/netappaccounts/capacitypools/volumes  
Recommendation ID: 6119884c-ce77-403d-ae24-9761e6d0cbfe  

<!--6119884c-ce77-403d-ae24-9761e6d0cbfe_end-->

<!--64936c6e-8236-4875-8234-109ab34576fe_begin-->

#### Upgrade Azure NetApp Files volumes to standard networking to ensure continued support  
  
In October 2026, Azure NetApp Files volumes move from Basic to Standard networking. Standard applies your existing user-defined routes (UDRs) and network security group (NSG) rules. Review routes and rules, and set any custom MTU over 1500 to a supported value.  
  
**Potential benefits**: Improve network feature support  

**Impact:** Low
  
For more information, see [Guidelines for Azure NetApp Files network planning](/azure/azure-netapp-files/azure-netapp-files-network-topologies#considerations)  

ResourceType: microsoft.netapp/netappaccounts/capacitypools/volumes  
Recommendation ID: 64936c6e-8236-4875-8234-109ab34576fe  

<!--64936c6e-8236-4875-8234-109ab34576fe_end-->

<!--1b9efad5-3113-43b6-9b06-3d1dceba5233_begin-->

#### Prevent authentication issues with Azure NetApp Files: Delay or roll back Windows updates KB5126655 and KB5126651  
  
SMB volume creation might fail after you install Windows updates KB5126655 or KB5126651. If you haven't installed them, delay the upgrade. If you installed them, roll them back to restore SMB volume creation.  
  
**Potential benefits**: Improve volume creation success rates  

**Impact:** High
  
For more information, see [SMB FAQs for Azure NetApp Files](/azure/azure-netapp-files/faq-smb)  

ResourceType: microsoft.netapp/netappaccounts  
Recommendation ID: 1b9efad5-3113-43b6-9b06-3d1dceba5233  

<!--1b9efad5-3113-43b6-9b06-3d1dceba5233_end-->

<!--articleBody-->
