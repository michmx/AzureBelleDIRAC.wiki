
## Azure Account

A Microsoft account is needed to try Azure. Go to the [Azure Portal](https://azure.microsoft.com/en-us/free/) and create a free trial account.

## Azure Client

Install the [client for Azure](https://azure.microsoft.com/en-us/documentation/articles/xplat-cli-install/), login and change the mode.

 To login:  
 
 ```
 $ azure login
 ```

 Change mode to Azure Resource Manager:  

 ```
 $ azure config mode arm
 ```

## Resource Group

The Resource Group is the main concept in the Resource Manager model. A Resource Group can include all the resources for the development, or only those resources that you want to manage as a group. 

To make easier the management, all the resources required for a VM will be included in a Resource Group. The advantage is you can deploy, manage, and monitor all the resources for the Virtual Infrastructure as a group, rather than handling these resources individually. 

In this example, we are using the name **TestingDIRAC** and the region is **japaneast**.

 ```
 $ azure group create TestingDIRAC japaneast
 ```

Is important to choose the same [region](https://azure.microsoft.com/en-us/regions/) for all the resources, otherwise charges will be applied for transfers between regions.

To confirm the group was created:  
 
 ```
 $ azure group list
 ```

From here, the required resources can be implemented in Azure _by hand_ or with JSON templates. The first helps to understand how the Azure infrastructure works, and the second one is the natural choice for the deployment of virtual machines ready to work as a DIRAC resource.


## Implementation by hand

To deploy a Virtual Machine, a Storage Account, a Container and a Key Vault are required. A short description of each component is included in each step.

### Storage Account


Create a Storage Account, where the containers of files (like the OS images or VHD's) will be located. In our testing, the name of the Storage Account will be **BelleStorage**:
 
 ```
 $ azure resource create TestingDIRAC bellestorage "Microsoft.Storage/storageAccounts" "japaneast" -o "2015-06-15" -p '{"accountType": "Standard_LRS"}'
 ```

 or

 ```
 $ azure storage account create bellestorage --resource-group TestingDIRAC --location japaneast --kind Storage --sku-name PLRS
    
 ```

 Confirm is created:  
 
 ```
 $ azure resource list TestingDIRAC  
 $ azure storage account show bellestorage
 ```

Then list storage account keys:  
 
 ```
 $ azure storage account keys list bellestorage --resource-group TestingDIRAC
 ```

 Keep the **key1**, is the one used to interact with the storage account.

### Containers

Create a container to storage the CernVM VHD file. Here, we use the name **CernVM-image** for the container:

 ```
 $ azure storage container create --account-name bellestorage --account-key <key1> --container CernVM-image
 ```

Once created, we can upload the VHD file of CernVM to the container:

 ```
 $ azure storage blob upload --blobtype page --account-name BelleStorage --account-key <key1> --container CernVM-image path/to/disk/yourdisk.vhd
 ```

Create a container for the hard disk of the virtual machines (VHD). In our example, we call it **vhd-files**:

 ```
 $ azure storage container create --account-name BelleStorage --account-key <key1> --container vhd-files
 ```

### Key Vault

Create a Key Vault, a encrypted space to store passwords:
 
 ```
 $ azure keyvault create --vault-name BelleKeys --resource-group TestingDIRAC --location japaneast
 ```

Then, you can upload a password as a 'secret', in this exercise with the name **VMPassword**, for the virtual machines:

```
 $ azure keyvault secret set --vault-name BelleKeys --secret-name VMPassword --value <yourPassword>
```

To list the available secrets in your keyvalult:

```
$ azure keyvault secret list --vault-name 'BelleKeys'
```

## Implementation using JSON templates

WIP