## Deploying a Virtual Machine

The advantage of the Azure Resource Manager (ARM) is the possibility to deploy resources using JSON templates. With a single-line command and two JSON files, a full Virtual Machine with a public IP address can be deployed:

 ```
 $ azure group deployment create -f azuredeploy.json -e azuredeploy.parameters.json -g TestingDIRAC -n testingDeploy
 ```

Note that the resource group **TestingDIRAC** should exist (Check the [first steps](https://github.com/michmx/AzureBelleDIRAC/wiki/First-steps#resource-group)).



## Template to deploy the Virtual Machine

The JSON file contains three important properties:
 * **Parameters**: Contains the parameters required to deploy the VM, as the name, the user and password, the OS image, etc. Each parameter contains the type and a description as metadata. The value of the parameters is passed in another file at the moment of the deployment.

 * **Variables**: Values defined to be used in the deployment of the resources. Can or cannot use parameters in the definition.

 * **Resources**: The objects to be deployed. Details in the structure and properties of the resources should be found in [the Azure documentation](https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-cli-deploy-templates/).


## Parameters 

Look at the [azuredeploy.parameters.json](https://github.com/michmx/AzureBelleDIRAC/blob/master/azuredeploy.parameters.json) file in the repository. This contains the parameters that we are using to deploy the virtual machine.

Two important things are: 

1. The location of the OS image, which is obtained looking at the web address of the [blob](https://github.com/michmx/AzureBelleDIRAC/wiki/First-steps#containers).

```
"osDiskVhdUri": {
    "value": "https://cernstorageaccount.blob.core.windows.net/vm-images/cernvm-3.6.5.vhd"
},
```

2. The password of the user defined in the parameters, who should be located in a [KeyVault](https://github.com/michmx/AzureBelleDIRAC/wiki/First-steps#passwords). 

```
"adminPassword": {
    "reference":{
        "keyVault":{
            "id":"/subscriptions/fcb66b32-3e4f-4aad-8426-def85c5880f0/resourceGroups/TestingVMmich/providers/Microsoft.KeyVault/vaults/VaultKey1"
        },
        "secretName":"VMPassword"
    }
},
```

The rest of the parameters are self-explanatory. For more details, please look at the [Azure documentation](https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-cli-deploy-templates/).

## Control of the Virtual Machines with the client

Remember: once you have the JSON files ready, you can deploy a VM with one-line command:

 ```
 $ azure group deployment create -f azuredeploy.json -e azuredeploy.parameters.json -g TestingVMmich -n testingDeploy
 ```

To show the virtual machines deployed in Azure:

```
$ azure vm list TestingVMmich
```

If the virtual machines were deployed with a virtual network (like our example), you can look at the public IP of the resources:

```
$ azure vm list-ip-address
```

To stop the VM, just type:

```
$ azure vm stop TestingVMmich CernVMtest
```

To stop the VM is not enough to stop the billing. If you want to free the resources:

```
$ azure vm deallocate TestingVMmich CernVMtest
```

More details in the control of the VM with the client in the [documentation](https://azure.microsoft.com/en-us/documentation/articles/azure-cli-arm-commands/).