1. [Compiling the Server Plugin](#compiling-the-server-plugin)
 1. [Using the Makefile](#using-the-makefile)
 2. [Using an IDE](#using-an-ide)
3. [Compiling the Python Client Library](#compiling-the-python-client-library)
4. [Running the Tests](#running-the-tests)

### Compiling the Server Plugin

#### Using the Makefile

1. Install the required dependencies.

 You will need to install the MonoDevelop command line tool `mdtool`, Mono runtime and development libraries, the Protocol Buffers compiler, Inkscape and the `unzip` command line tool.

 On Linux, you should be able to use your package manager. For example using apt:

 `apt-get install mono-complete monodevelop protobuf-compiler inkscape unzip`

 Alternatively, you can install the Protocol Buffers compiler from source: https://code.google.com/p/protobuf/

 On Ubuntu 13.10, you may want to use a more recent version of MonoDevelop than that provided in the apt repositories. The latest version can be installed from a ppa as follows:

 ```
 add-apt-repository ppa:keks9n/monodevelop-latest
 apt-get update
 apt-get install monodevelop-latest
 ```

1. Set the path to your KSP directory.

 The build scripts need to know where your KSP directory is. This is specified by the `KSP_DIR` environment variable. In Linux this can be set using:

 ```
 export KSP_DIR="/path/to/Kerbal\\ Space\\ Program"
 ```

 Note: The path needs to be an absolute path and any spaces need to be escaped using `\\`

1. Compile the plugin binaries.

 Running `make build` compiles the protocol buffer .proto files into C# classes, and compiles kRPC.dll and kRPCSpaceCenter.dll using the MonoDevelop command line tool.

1. Collect together all the plugin files.

 Running `make dist` will collect together all of the plugin files that need to go into your GameData directory, and places them in a directory called `dist`.

1. Copy the plugin files to KSP's GameData directory.

 You can either manually copy the files from the `dist` directory to your GameData directory, or run the following command (passing the path to your KSP install directory):

 `make install KSP_DIR="/home/djungelorm/Kerbal Space Program"`

#### Using an IDE

1. Install the Protocol Buffers compiler (as above).

 For example, on Linux, using your package manager:

 `apt-get install protobuf-compiler`

2. Compile the protocol buffer .proto files into C# classes:

 `make protobuf-csharp`

3. Open the solution file `kRPC.sln` in your IDE.

### Compiling the Python Client Library

The source code for the python client library can be found in the directory `python`. You can install it from source as follows:

1. Install the Protocol Buffers python package, for example using pip:

   `pip install protobuf`

   Or, alternatively, you can install it from source: https://code.google.com/p/protobuf

2. Compile the Protocol Buffers .proto files to .py files using:

   `make protobuf`

3. Install the krpc python package:

   `python setup.py install`

### Running the Tests

The project contains unit tests for the server code (using NUnit) and for the python client code (using unittest), and integraton tests to test the SpaceCenter API when a copy of KSP is running. The tests can be run using `make test` (after compiling everything using `make build`).

Running the NUnit tests requires `nunit-console` to be installed. For example, on Linux, using your package manager:

`apt-get install nunit-console`
