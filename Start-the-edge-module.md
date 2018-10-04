> Ensure you have deployed all dependencies to Azure and all environment variables are set.  if you have not done so yet follow the instructions at [[Deploy dependencies and start the cloud services]].

## Simple setup

1. Open a command prompt in e.g. ``c:\opctwin`` or ``~/opctwin`` folder, then ``git clone https://github.com/Azure/azure-iiot-opc-twin-module``
2. Open the .env file and copy the value as <iothubowner-connectionstring> for the ``PCS_IOTHUB_CONNSTRING`` key for the next step.
3. ``cd cli`` and run ``dotnet run –C <iothubowner-connectionstring> --add demo twin``.  Copy the resulting connection string for the next step.
4. ´cd ..´ and run ``docker build -t edge . `` and ``docker run -e EdgeHubConnectionString=<previously created connection string> -it edge`` to start the edge module.

## Production setup

1. Follow the instructions [here](https://docs.microsoft.com/en-us/azure/iot-edge/quickstart) to install iotedge and deploy modules:  .  
2. As one of the modules to deploy, and depending on the deployment target's docker platform, choose...

  - *Linux x86*: ``mcr.microsoft.com/iotedge/opc-twin:latest``  
  - *Linux arm*: ``mcr.microsoft.com/iotedge/opc-twin:latest-arm32v7``  
  - *Windows*: ``mcr.microsoft.com/iotedge/opc-twin:windows-amd64``

***
### OPC Servers

You can run any OPC UA server connected to the same network as the running edge module.  However, to run the Wiki demos, start the OPC foundation sample server by running ``docker run -it marcschier/azure-iiot-opc-twin . --sample -p 51210``.


