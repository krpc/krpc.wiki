kRPC is a Remote Procedure Call server for Kerbal Space Program. It allows you to control the game using a scripting language, such as Python, run outside of KSP.

kRPC is programming language and runtime agnostic. This means you can interact with it from any programming language (as long as it can communicate over a TCP connection) and you can run your program using any compiler/interpreter/virtual machine you like.

Performing this communication manually requires a lot of boilerplate code, therefore kRPC comes with a client library for Python to make using it easier. Client libraries for other languages may be added in the future.

1. [Quick Start Guide](#quick-start-guide)
2. [Installation](#installation)
3. [Python Scripting](#python-scripting)
4. [kRPC Architecture](#krpc-architecture)
5. [Writing 3rd Party Plugins](#writing-3rd-party-plugins)
6. [Adding Support for New Languages](#adding-support-for-new-languages)

### Quick Start Guide

1. <a href="https://kerbalstuff.com/mod/636/kRPC:%20Remote%20Procedure%20Call%20Server" target="_blank">Download the server plugin</a>, extract it and copy the GameData folder to your KSP installation.

2. Install the python client using pip, by running the following command:

   `pip install krpc`

   > Note: The python client currently only supports Python 2

3. Launch KSP, switch to a vessel and start the server using the kRPC window.

4. Write a python script that connects to the server and sends commands to KSP. Here's a simple example that connects to the server at activates the current vessel's next stage:

   ```python
   import krpc
   conn = krpc.connect(name='My awesome script')
   conn.space_center.active_vessel.control.activate_next_stage()
   ```

Documentation for all of the procedures provided by kRPC [can be found here](SpaceCenter-Service).

More example python scripts [can be found here](Example-Scripts).

A more extensive example [can be found here](/djungelorm/krpc/blob/latest-version/python/bin/example.py).

### Installation

There are two components that you need to install:

1. The kRPC server plugin. [Download the latest release](https://github.com/djungelorm/krpc/releases), extract it and copy the GameData folder to your KSP installation.

   If you prefer to compile the plugin binaries yourself, [see here for instructions](Compiling).

2. A kRPC client library for the language you want to use. Currently, kRPC only comes with support for python (version 2.x).

  The python client library can be installed using pip, by running the following command:

  `pip install krpc`

  Alternatively it can be installed from source, by [downloading the latest release from pypi](https://pypi.python.org/pypi/krpc). When installing from source, you will also need to install [protobuf](https://code.google.com/p/protobuf/) using:

  `pip install protobuf`

### Python Scripting

To connect to a server do the following:
```python
import krpc
conn = krpc.connect(name='My awesome script')
```

The `conn` object can then be used to run procedures. For example, the following prints the altitude of the active vessel:
```python
vessel = conn.space_center.active_vessel
print vessel.flight().altitude
```

More example scripts [can be found here](Example-Scripts).

A more extensive example [can be found here](/djungelorm/krpc/blob/latest-version/python/bin/example.py).

### kRPC Architecture

kRPC consists of two components: a server and a client. The server plugin (provided by kRPC.dll) runs inside KSP. It provides a collection of 'procedures' that clients can run. These procedures are arranged in groups called 'services' to keep things organized. It also provides an in-game user interface that can be used to start/stop the server, change settings and monitor active clients.

Clients run outside of KSP. This gives you the freedom to run scripts in whatever environment you want. A client communicates with the server to run procedures. kRPC comes with a Python client library that implementes the communication protocol, making it easy to write Python scripts that can talk to the server. Client libraries for other languages may be added in the future. kRPC also supports multiple concurrent clients.

kRPC comes with a collection of standard functionality for interacting with craft, contained in a service called 'SpaceCenter'. This service provides procedures for things like getting flight/orbital data and controlling the active vessel. This service is provided by kRPCSpaceCenter.dll. Documentation for the procedures provided by this service [can be found here](SpaceCenter-Service).

### Writing 3rd Party Plugins

[See here for details](Service-API) on how to add new procedures from your own plugin to kRPC.

### Adding Support for New Languages

[See here for details](RPC-Protocol) of the RPC protocol, which specifies how to communicate with the server.
