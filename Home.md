kRPC is a request/response server that runs in KSP, that allows you to control the game using an external scripting language. You can write a script that sends commands to the server, and receive responses from it. For example, a request could be to modify the control inputs of the craft, or to get orbital data.
kRPC is programming language and runtime agnostic. This means you can control your craft from any programming language (as long as it can serialize data to a TCP connection) and you can run your program using any compiler/interpreter/virtual machine you like.

It consists of two components: a server and a client. The server provides 'Procedures' that the client can run (hence the name 'Remote Procedure Call', or RPC for short). These procedures are arranged in groups called 'Services', to keep things organized.

The server is a plugin that runs inside KSP. The core functionality is provided by kRPC.dll. This includes the in-game user interface, the client-server communication layer and the [Service API](Service-API) which 3rd party plugins can use to add functionality to the server. kRPCServices.dll is included with kRPC, and provides a collection of standard procedures in a service called [SpaceCenter](SpaceCenter-Service). This includes basic autopiloting and querying of flight data.

The client runs outside of KSP. This gives you the freedom to run scripts in whatever environment you want. The client communicates with the server to run procedures. kRPC includes a Python client library (python/krpc.py), that provides all the functionality needed to write a Python script to execute Remote Procedure Calls. See python/bin/example.py for an example script. The python krpc client requires the python `protobuf` package to work (just `pip install protobuf`).

### Writing a Python Client Script

To connect to a server do the following:
```python
import krpc
conn = krpc.connect(name='My awesome script')
```

The `conn` object can then be used to run procedures.
For example, the following prints the altitude of the active vessel:
```python
vessel = conn.SpaceCenter.ActiveVessel
print vessel.OrbitalFlight.Altitude
```

A more detailed example script [can be found here](/djungelorm/krpc/blob/master/python/example.py).
API documentation for the SpaceCenter service, that provides access to flight data and basic autopiloting [can be found here](SpaceCenter-Service).

### Writing 3rd Party Plugins

[See here for details](Service-API) on how to add functionailty to kRPC using the Service API.