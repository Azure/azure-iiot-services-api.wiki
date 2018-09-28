> The following presumes that you have installed all necessary tools.  If you have not done so, follow the instructions in [[Install tools]].

## Deploy and start twin services and console

1.	Open a command prompt or terminal window create and change to a ``c:\opctwin`` or ``~/opctwin`` folder, then ``git clone https://github.com/Azure/azure-iiot-opc-twin-api``
2.	``cd azure-iiot-opc-twin-api``
3.	Run ``pcs -t remotemonitoring -s local`` and follow all the prompts. Once complete, you will have deployed all Azure dependencies, including Azure IoT Hub and Azure Storage.
4.	Copy the copy the environment variables displayed as a result of the previous step to a new ``.env`` file in the current folder.  Sample content of the file is shown below.  (On Windows type ``notepad .env``, then copy the variables from the prompt into notepad and save). 
5.	Run ``docker-compose up``.  Now all opc-twin cloud services are running.
6.	Run ``docker build -t cli .`` and ``docker run -it cli console``.  This will give you a opc-twin CLI console which you will later.

***
##### A sample output of the pcs tool and thus the resulting content of the .env file is shown here...
```
PCS_IOTHUBREACT_ACCESS_CONNSTRING=HostName=samplehub.azure-devices.net;SharedAccessKeyName=iothubowner;SharedAccessKey={key removed}
PCS_IOTHUB_CONNSTRING=HostName=samplehub.azure-devices.net;SharedAccessKeyName=iothubowner;SharedAccessKey={key removed}
PCS_STORAGEADAPTER_DOCUMENTDB_CONNSTRING=AccountEndpoint=https://documentdb-sample.documents.azure.com:443/;AccountKey={key removed};
PCS_TELEMETRY_DOCUMENTDB_CONNSTRING=AccountEndpoint=https://documentdb-sample.documents.azure.com:443/;AccountKey={key removed};
PCS_TELEMETRYAGENT_DOCUMENTDB_CONNSTRING=AccountEndpoint=https://documentdb-sample.documents.azure.com:443/;AccountKey={key removed};
PCS_IOTHUBREACT_HUB_ENDPOINT=Endpoint=sb://iothub-ns-iothub-123456789.servicebus.windows.net/
PCS_IOTHUBREACT_HUB_PARTITIONS=4
PCS_IOTHUBREACT_HUB_NAME=samplehub
PCS_IOTHUBREACT_AZUREBLOB_ACCOUNT=samplestorage
PCS_IOTHUBREACT_AZUREBLOB_KEY={key removed}
PCS_IOTHUBREACT_AZUREBLOB_ENDPOINT_SUFFIX=core.windows.net
PCS_ASA_DATA_AZUREBLOB_ACCOUNT=samplestorage
PCS_ASA_DATA_AZUREBLOB_KEY={key removed}
PCS_ASA_DATA_AZUREBLOB_ENDPOINT_SUFFIX=core.windows.net
PCS_EVENTHUB_CONNSTRING=Endpoint=sb://eventhubnamespace-sample.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey={key removed}
PCS_EVENTHUB_NAME=eventhub-sample
PCS_AUTH_REQUIRED=false
PCS_AZUREMAPS_KEY=static
```

