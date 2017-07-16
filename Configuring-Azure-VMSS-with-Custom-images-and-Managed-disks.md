## I. Installing and Configuring base images
1. Provision an instance and install all required softwares.
2. Generalize instance and create an 'image' of it.
3. Create VMSS with this custom 'image' name using azure-cli.

 **azure-cli command** 

 > `az vmss create --image <image_name> --name <vmss_name> --resource-group <resource_group_name> --admin-username 
 <admin_username> --authentication-type password --instance-count <count> --vnet-name <virtual_network_name> --subnet 
 <subnet_name>`


## II. Accessing Scale set VMs 
1. Provision an Bastion host in same Vnet for accessing to Scale set VM's or manually (using azure cli) set VMSS load balancer's backendpool 'target port' to 3389 (by default 22) for RDP to Windows machines.

## III. Managing Scale set VMs
1. If 'image' needs to be updated i.e, if any applications needs to be upgraded then provision a new server with same 'image' and perform the upgrades.
2. Now again Generalize the VM and create a new 'image' like before.
3. Download, configure and use this python tool [VMSSdashboard](https://github.com/MurthyCloudConfigurations/vmssdashboard) to visualize scale sets and for easily managing/upgrading scale sets VM images.
4. Create Service principal for this tool in Azure portal([Service-principal](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal)).

## IV. Updating custom images
**There are many ways this can be done but, here are two scenarios which are tested:**

**Scenario 1 (using VMSSdashboard tool):** 
* Once VMSSdashboard is configured open it and you can find image name beside _Update model_ button as _image\<image_name>_ (if its a custom image). 
* Specify new image name like 'images/<image_name>' and click on _Update model_ button and now click on _Rolling Upgrade_ button to update VMs with new image.

**Scenario 2 (using Azure portal and Azure cli):** 
* Open [Azure resources](https://resources.azure.com/) and _goto your subscriptions -> Resource group -> providers -> Microsoft.Compute -> virtualmachineScalesets -> your Scale Set_
* In the retrieved data update value of **imageReference.id** to your new image id and execute below command in azure cli:

	> `az vmss update-instances --instance-id <vm_number> -g <resource_group_name>  --name <vmss_name>`


    ![VMSSdashboard](https://raw.githubusercontent.com/gbowerman/vmssdashboard/master/docs/vmsseditor-img.png)

***

## References:
* https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-scale-set
* https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal
* https://github.com/gbowerman/vmssdashboard
