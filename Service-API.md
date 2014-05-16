The mechanism by which C# code can add functionality to the server is called the _Service API_. It consists of a collection of C# attributes (in namespace `KRPC.Service.Attributes`) that are applied to C# classes, methods and properties to make them visible through the server. When the kRPC server starts, it scans all loaded assemblies looking for classes, methods and properties with these attributes.

 1. [Introductory Example](#introductory-example)
 2. [KRPCService](#krpcservice)
 3. [KRPCProcedure](#krpcprocedure)
 4. [KRPCClass](#krpcclass)
 5. [KRPCMethod](#krpcmethod)
 6. [KRPCProperty](#krpcproperty)
 7. [KRPCEnum](#krpcenum)
 8. [Identifiers](#identifiers)
 9. [Serializable Types](#serializable-types)
 10. [Example](#example)

### Introductory Example

The following example implements a basic service that can control the throttle and staging of the active vessel:
```cs
using KRPC.Service.Attributes;

namespace LaunchControl {

    [KRPCService]
    public class LaunchControl {

        [KRPCProperty]
        public static void Throttle {
            get { return FlightInputHandler.state.mainThrottle; }
            set { FlightInputHandler.state.mainThrottle = value; }
        }

        [KRPCProcedure]
        public static void ActivateStage ()
        {
            Staging.ActivateNextStage ();
        }
    }
}
```
The following example shows how this service can be used from a python client:
```python
import krpc
ksp = krpc.connect()
ksp.launch_control.throttle = 1
ksp.launch_control.activate_stage()
```

### KRPCService

This attribute is applied to a static class, to indicate that all methods,
properties and classes declared within are part of the given service.

The name of the service is set to the name of the class.
Alternatively a different name can be specified using the `Name` parameter of
the attribute.

Multiple services with the same name can be declared, as long the classes,
procedures and methods they contain have unique names.
The services will be merged to appear as a single service on the server.

The type to which this attribute is applied must satisfy the following criteria:

 * The type must be a class.
 * The class must be `public static`.
 * The name of the class (or the `Name` parameter) must be a valid [kRPC identifier](#identifiers).
 * The class must not be nested within another class that has the `KRPCService`
   attribute, i.e. services cannot be nested.

#### Examples

```cs
[KRPCService]
public static class EVA {
    ...
}
```

The following achieves the same as above, but allows you to use a different C#
class name to the service name.

```cs
[KRPCService (Name = "EVA")]
public static class MyEVAService {
    ...
}
```

### KRPCProcedure

This attribute is applied to static methods, to add them to the server as procedures.

The method to which this attribute is applied must satisfy the following criteria:

 * The method must be `public static`.
 * The name of the method must be a valid [kRPC identifier](#identifiers).
 * The method must be declared inside a class that is a [kRPC service](#krpcservice).
 * The parameter types and return type must be [types that can be serialized](#serializable-types).
 * Parameters can have default arguments.

#### Examples

The following defines a service called `EVA` and adds a `PlantFlag` procedure
that takes two parameters and returns a `Flag` object.

```cs
[KRPCService]
public static class EVA {
    [KRPCProcedure]
    public static Flag PlantFlag (string name, string description)
    {
        ...
    }
}
```

### KRPCClass

This attribute is applied to non-static classes.
It registers the class with the server, so that references to instances of
the class can be passed between client and server, and clients can call methods
on instances of the class.

A kRPC class must be part of a service, just like a kRPC procedure.
However, it would be restrictive if the class had to be declared as a nested
class inside a class with the KRPCService attribute.
Therefore, a kRPC class can be declared outside of any service if it has the
`Service` parameter set to the name of the service that it is part of.
Also, the service that the `Service` parameter refers to does not have to exist.
If it does not exist, an empty service with the given name is created.

The class to which this attribute is applied must satisfy the following criteria:

 * The class must be `public` and not `static`.
 * The name of the class must be a valid [kRPC identifier](#identifiers).
 * The class must either be declared inside a class that is a [kRPC service](#krpcservice),
   or have it's `Service` parameter set to the name of the service it is part of.

#### Examples

```cs
[KRPCService]
public static class EVA {
    [KRPCClass]
    public class Flag {
        ...
    }
}
```

The following achieves the same as above, but doesn't require the `Flag` class to
be declared as a nested class.

```cs
[KRPCClass (Service = "EVA")]
public class Flag {
    ...
}
```

### KRPCMethod

This attribute is applied to non-static methods inside a [kRPC class](#krpcclass).
This allows a client to call methods on an instance of a class.

The method to which this attribute is applied must satisfy the following criteria:

 * The method must be `public` and not `static`.
 * The name of the method must be a valid [kRPC identifier](#identifiers).
 * The method must be declared in a [kRPC class](#krpcclass).
 * The parameter types and return type must be [types that can be serialized](#serializable-types).
 * Parameters can have default arguments.

#### Examples

```cs
[KRPCClass (Service = "EVA")]
public class Flag {
    [KRPCMethod]
    void Remove()
    {
        ...
    }
}
```

### KRPCProperty

This attribute is applied to properties, and comes in two flavors.

The first is when it is applied to static properties in a [kRPC service](#krpcservice).
In this case, the property must satisfy the following criteria:

 * Must be `public static` and have a least one publicly accessible getter or setter.
 * The name of the property must be a valid [kRPC identifier](#identifiers).
 * Must be declared inside a [kRPC service](#krpcservice).

The second is where it is applied to non-static properties in a [kRPC class](#krpcclass).
In this case, the property must satisfy the following criteria:

 * Must be `public` and not `static`, and have a least one publicly accessible getter or setter.
 * The name of the property must be a valid [kRPC identifier](#identifiers).
 * Must be declared inside a [kRPC class](#krpcclass).

#### Examples

Applied to a static property in a service:
```cs
[KRPCService]
public static class EVA {
    [KRPCProperty]
    public Flag LastFlag
    {
        get { ... }
    }
}
```

Applied to a non-static property in a class:
```cs
[KRPCClass (Service = "EVA")]
public class Flag {
    [KRPCProperty]
    public void Name { get; set; }

    [KRPCProperty]
    public void Description { get; set; }
}
```

### KRPCEnum

This attribute is applied to enumeration types.
It registers the type and its possible values with the server.

A kRPC enumeration must be part of a service, just like a kRPC class.
Similarly to a kRPC class, a kRPC enumeration can be declared outside of a
service if it has the `Service` parameter set to the name of the service that it
is part of.

The enumeration to which this attribute is applied must satisfy the following criteria:

 * The enumeration must be `public` and not `static`.
 * The name of the enumeration must be a valid [kRPC identifier](#identifiers).
 * The enumeration must either be declared inside a class that is a [kRPC service](#krpcservice),
   or have it's `Service` parameter set to the name of the service it is part of.

### Identifiers

An identifier must only contain letters from the English alphabet, numbers and underscores.
An identifier must not start with an underscore.
Identifiers should follow [CamelCase](http://en.wikipedia.org/wiki/CamelCase) capitalization conventions.

> Note: Although underscores are permitted, they should be avoided as they are used for internal name mangling.

### Serializable Types

A type can only be used as a parameter or return type if the server knows how to serialize it.
The following types are serializable:

 * The C# types `double`, `float`, `int`, `long`, `uint`, `ulong`, `bool`, `string` and `byte[]`
 * Any protocol buffer message type
 * Any [kRPC class](#krpcclass)
 * Any [kRPC enumeration](#krpcenum)
 * Return types can be `void`

### Example

The following combines all the previous examples into a single example that
demonstrates the use of all the kRPC attributes.

```cs
[KRPCService]
public static class EVA {
  [KRPCProcedure]
  public static Flag PlantFlag (string name, string description)
  {
    ...
  }

  [KRPCProperty]
  public Flag LastFlag {
    get { ... }
  }
}

[KRPCClass (Service = "EVA")]
public class Flag {
  [KRPCProperty]
  void Name { get; set; }

  [KRPCProperty]
  void Description { get; set; }
}
```
