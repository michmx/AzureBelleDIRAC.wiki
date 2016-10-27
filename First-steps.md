
# First steps 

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

Create a resource group. In the resource group, all the resources will be deployed. In this example, we are using the name **TestingDIRAC** and the region is **japaneast**.

 ```
 $ azure group create TestingDIRAC japaneast
 ```

Is important to choose the same [region](https://azure.microsoft.com/en-us/regions/) for all the resources, otherwise charges will be applied for transfers between regions.

To confirm the group was created:  
 
 ```
 $ azure group list
 ```

## Storage Account

Then, create a Storage Account, where the containers of files (like the OS images or VHD's) will be located. In our testing, the name of the Storage Account will be **BelleStorage**:
 
 ```
 $ azure resource create TestingDIRAC BelleStorage "Microsoft.Storage/storageAccounts" "japaneast" -o "2015-06-15" -p '{"accountType": "Standard_LRS"}'
 ```

 or

 ```
 $ azure storage account create BelleStorage --resource-group TestingDIRAC --location japaneast --kind Storage --sku-name PLRS
    
 ```

 Confirm is created:  
 
 ```
 $ azure resource list TestingDIRAC  
 $ azure storage account show BelleStorage
 ```

Then list storage account keys:  
 
 ```
 $ azure storage account keys list BelleStorage --resource-group TestingDIRAC
 ```

 Keep the **key1**, is the one used to interact with the storage account.

## Containers

Create a container to storage the CernVM VHD file. Here, we use the name **CernVM-image** for the container:

 ```
 $ azure storage container create --account-name BelleStorage --account-key <key1> --container CernVM-image
 ```

Once created, we can upload the VHD file of CernVM to the container:

 ```
 $ azure storage blob upload --blobtype page --account-name BelleStorage --account-key <key1> --container CernVM-image path/to/disk/yourdisk.vhd
 ```

Create a container for the hard disk of the virtual machines (VHD). In our example, we call it **vhd-files**:

 ```
 $ azure storage container create --account-name BelleStorage --account-key <key1> --container vhd-files
 ```

## Passwords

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