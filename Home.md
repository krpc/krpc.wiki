kRPC is a Remote Procedure Call server for Kerbal Space Program. It allows you to control the game using a scripting language, such as Python, run outside of KSP.

kRPC is programming language and runtime agnostic. This means you can interact with it from any programming language (as long as it can communicate over a TCP connection) and you can run your program using any compiler/interpreter/virtual machine you like.

However performing this communication manually is tricky. Therefore kRPC comes with a client library for Python to make using it easier. Client libraries for other languages may be added in the future.

1. [Quick Start Guide](#quick-start-guide)
2. [Installation](#installation)
3. [Python Scripting](#python-scripting)
4. [kRPC Architecture](#krpc-architecture)
5. [Writing 3rd Party Plugins](#writing-3rd-party-plugins)
6. [Adding Support for New Languages](#adding-support-for-new-languages)
7. [Connection Protocol](#connection-protocol)

### Quick Start Guide

1. [Download the server plugin](https://github.com/djungelorm/krpc/releases), extract it and copy the GameData folder to you copy of KSP
2. Install the python client using pip. E.g. run the following on the command line:

   `pip install krpc`
3. Launch KSP, switch to a vessel and start the server using the kRPC window.
4. Write a python script that connects to the server and sends commands to KSP. Here's a simple example that connects to the server at activates the current vessel's next stage:

   ```python
   import krpc
   conn = krpc.connect(name='My awesome script')
   conn.space_center.active_vessel.control.activate_next_stage()
   ```

Documentation for all of the procedures provided by kRPC [can be found here](SpaceCenter-Service).

More example scripts [can be found here](Example-Scripts).

### Installation

There are two components that you need to install:

1. The kRPC server plugin. [Download the latest release](https://github.com/djungelorm/krpc/releases), extract it and copy the GameData folder to your copy of KSP.

   If you prefer to compile the plugin binaries yourself, [see here for instructions](Compiling).

2. A kRPC client library for the language you want to use. Currently, kRPC only comes with support for python.

  The python client library can be installed using pip, by running the following command:

  `pip install krpc`

  Alternatively it can be installed from source, by [downloading the latest release from pypi](https://pypi.python.org/pypi/krpc). When installing from source, you will also need to install protobuf using:

  `pip install protobuf`

### Python Scripting

To connect to a server do the following:
```python
import krpc
conn = krpc.connect(name='My awesome script')
```

The `conn` object can then be used to run procedures.
For example, the following prints the altitude of the active vessel:
```python
vessel = conn.space_center.active_vessel
print vessel.flight.altitude
```

A more extensive example [can be found here](/djungelorm/krpc/blob/v0.1.0/python/bin/example.py).

And more example scripts [can be found here](Example-Scripts).

### kRPC Architecture

kRPC consists of two components: a server and a client. The server plugin (provided by kRPC.dll) runs inside KSP. It provides a collection of 'procedures' that clients can run. These procedures are arranged in groups called 'services' to keep things organized. It also provides a user interface that can be used to start/stop the server, change settings and monitor active clients.

The client runs outside of KSP. This gives you the freedom to run scripts in whatever environment you want. The client communicates with the server to run procedures. kRPC comes with a Python client library that implementes this communication protocol, making it easy to write Python scripts that talk to the server. Client libraries for other languages may be added in the future.

kRPC also comes with a collection of basic procedures for interacting with craft, contained in a service called 'SpaceCenter'. This service provides procedures for things like getting flight/orbital data and controlling the active vessel. This service is provided by kRPCSpaceCenter.dll. Documentation for the procedures provided by this service [can be found here](SpaceCenter-Service).

### Writing 3rd Party Plugins

[See here for details](Service-API) on how to add functionality to kRPC using
the Service API.

### Adding Support for New Languages

[See here for details](Server-Communication) for details on how to communicate with the server in order to implement a client library for a new language.

### Connection Protocol

 * kRPC starts a TCP server (when you click start server in the GUI) that listens for connections from 127.0.0.1:50000 (by default).
 * When a client connects, it sends an 8 byte hello message to the server.
 * If the message is incorrect, or the server doesn't receive enough data within 15 seconds, the connection is terminated.
 * The client then sends a UTF-8 encoded string identifier (up to 32 bytes) to the server.
 * If the identifier is a valid string, a pop-up appears in game (showing the identifier and IP address of the client) requesting the player to allow or deny the connection.
 * If the connection is allowed, further data received by the server is deserialized using [protocol buffers](https://developers.google.com/protocol-buffers/). Valid requests result in an appropriate server response, and invalid ones or malformed data result in an error response being sent to the client.