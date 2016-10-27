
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

## Resource Group and Storage Account

Create a resource group. In the resource group, all the resources will be deployed. In this example, we are using the name ---TestingVMmich-- and the region is **japaneast**.

 ```
 $ azure group create TestingVMmich japaneast
 ```

Is important to choose the same [region](https://azure.microsoft.com/en-us/regions/) for all the resources, otherwise charges will be applied for transfers between regions.

To confirm the group was created:  
 
 ```
 $ azure group list
 ```

Create an Storage Account:
 
 ```
 $ azure resource create TestingVMmich cernstorageaccount "Microsoft.Storage/storageAccounts" "japaneast" -o "2015-06-15" -p '{"accountType": "Standard_LRS"}'
 ```

 or

 ```
 $ azure storage account create cernstorageaccount --resource-group TestingVMmich --location “japaneast" --kind Storage --sku-name PLRS
    
 ```

 Confirm is created:  
 
 ```
 $ azure resource list TestingVMmich  
 $ azure storage account show cernstorageaccount
 ```

Then list storage account keys:  
 
 ```bash
 $ azure storage account keys list cernstorageaccount --resource-group TestingVMmich
 ```

 Keep the **key1**, is the one used to interact with the storage account.

## Containers

Create a container:  

 ```bash
 $ azure storage container create --account-name cernstorageaccount --account-key <key1> --container vm-images
 ```

Upload the vhd file:  

 ```bash
 $ azure storage blob upload --blobtype page --account-name cernstorageaccount --account-key <key1> --container vm-images path/to/disk/yourdisk.vhd
 ```

Create a container for the HDD of the virtual machines (vhd):

 ```
 $ azure storage container create --account-name cernstorageaccount --account-key <key1> --container vhd
 ```

## Passwords

Create a Key Vault (to store passwords):
 
 ```
 $ azure keyvault create --vault-name ‘KeyVault1' --resource-group ’TestingVMmich' --location ‘japaneast'
 ```

Then, you can upload a password as a **'secret'** for the virtual machines:

```
 $ azure keyvault secret set --vault-name 'VaultKey1' --secret-name 'VMPassword' --value <yourPassword>
```

To list the available secrets:

```
$ azure keyvault secret list --vault-name 'VaultKey1'
```