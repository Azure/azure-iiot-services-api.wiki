> The following assumes you have set up all demo prerequisites, in particular the services, the Twin Cloud Console CLI, and the edge components. 

## Demo 2: Discover all OPC UA servers running in the Edge network automatically.

You will be using the OPC Twin Cloud Console CLI to instruct the edge module to find and register all OPC UA servers in its network.  

Operators or IT can periodically scan the factory network and have the OPC twin add, remove or update the OPC UA server network topology in the Azure IoT Hub OPC Twin registry.

1. In the OPC Twin Console, run ``apps list`` and ``twins list``, the result should be empty lists, i.e. there are no applications registered.  If you see applications or twins, follow the cleanup steps below.
2. Run ``supervisors list`` and note down the ``supervisorId``.
3. Enable scanning on the supervisor by running e.g. ``supervisors update –d Scan –i <supervisorId> -r */24 –p 51000-52000 –P 2000 –a``.  
    - ``*/24`` limits the container network to 255 address subnet to speed up the demo
    - Only scan ports in the range ``51000-52000`` and use 2000 port probes to speed up the demo.  
    –a auto-activates all discovered twins.  This is a short cut. Normally an operator would manually activate/enable registered twins based on a enterprise workflow or audit.
    - You can change the configuration to your needs. For more information consult the console help.
4. Discovery takes around a minute. Run “apps list” a couple times until the demo OPC UA server application is.
5. Run ``twins list`` to see all endpoints. Select an id under ``registrations`` (=endpointId)
6. Run ``nodes browse –i <endpointId>`` to browse the root node of the endpoint's address space.

## CLEANUP

Note each ``applicationId`` in ``apps list`` and remove them by running: ``apps unregister -i <applicationId>``