> The following assumes you have set up all demo prerequisites, in particular the services, the Twin Cloud Console CLI, and the edge components. 

## Demo 1: Register the demo OPC UA server manually

You will be using the OPC Twin Cloud Console CLI to register the demo server using its **discovery url**.  

Operators or IT can manually add machines one by one into the Azure IoT Hub OPC UA Twin Registry with full descriptions by just knowing the server's discovery url.

1. In the OPC Twin Console, run ``apps list`` and ``twins list``, the result should be empty lists, i.e. there are no applications registered.
2. Run ``supervisors list``.  You should see the previously created and started Edge module's identity there.
3. Run ``apps add –u opc.tcp://localhost:51210 -a``
   * –a auto-activates all discovered twins (automatically).  This is a convenience short cut.  Normally an operator would manually activate/enable newly registered twins based on some form of security audit.
4. Run ``apps list`` a couple times until the application is returned (i.e. it was discovered and registered).  This should happen within seconds.
5. Note all sorts of information about the application that the edge added during registration, including public cert, product uri, etc.  Copy the ``applicationId``
6. Run ``twins list`` to see all endpoints.  Run ``apps get –i <applicationId>`` to see the same information, just related to the application.  Select an id under ``endpoints`` (endpointId)
6. Run ``nodes browse –i <endpointId>`` to browse the root node of the endpoint  

## CLEANUP

Note the ``applicationId`` in ``apps list`` and remove the application and related twins by running: ``apps unregister -i <applicationId>``