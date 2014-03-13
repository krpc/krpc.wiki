# Services API

The mechanism by which C# code adds functionality to the server is called the _Services API_.
It consists of a collection of C# attributes that are applied to C# classes,
methods and properties in order to add them to the server.

## KRPCService

This attribute is applied to a static class, to indicate that all methods,
properties and classes defined within are part of the given service.

The name of the service is set to the name of the class.
Alternatively a different name can be specified using the `Name` parameter of
the attribute.

Multiple services with the same name can be decalred, as long the classes,
procedures and methods they contain have unique names.
The services will be merged to appear as a single service on the server.

The type to which this attribute is applied must satisfy the following criteria:

 * The type must be a class.
 * The class must be `public static`.
 * The name of the class (or the `Name` parameter) must be a valid [kRPC identifier](#identifiers).
 * The class must not be nested within another class that has the `KRPCService`.
   attribute, i.e. services cannot be nested.

### Examples

```
[KRPCService (Name = "EVA")]
public static class EVAService {
  ...
}
```

## KRPCProcedure

This attribute is applied to static methods, to expose them as procedures.

The method to which this attribute is applied must satisfy the following criteria:

 * The method must be `public static`.
 * The name of the method must be a valid [kRPC identifier](#identifiers).
 * The method must be declared inside a class that is a [kRPC service](#krpcservice).
 * The parameter types and (optional) return type must be [types that can be serialized](#serializable-types).

### Examples

The following defines an `EVA.PlantFlag` procedure that takes two parameters and
returns a `Flag` object.

```
[KRPCService]
public static class EVA {
  [KRPCProcedure]
  public static Flag PlantFlag (string name, string description)
  {
    ...
  }
}
```

## KRPCClass

This attribute is applied to non-static classes.
References to instances of these classes can then be passed between client and server.

A kRPC class must belong to a service, just like procedures.
However, it would be restrictive if the class had to be declared as a nested
class inside a KRPCService.
Therefore, the class can be declared outside a service if it has the `Service`
parameter set to the name of the service that it's in.

The class to which this attribute is applied must satisfy the following criteria:

 * The class must be `public` and not `static`.
 * The name of the class must be a valid [kRPC identifier](#identifiers).
 * The class must either be declared inside a class that is a kRPC service, or
   have it's `Service` parameter set to the name of a service.

### Examples

```
[KRPCClass (Service = "EVA")]
public class Flag {
  ...
}
```

## KRPCMethod

This attribute is applied to non-static methods inside a [kRPC class](#krpcclass).
This allows a client to call methods on an instance of a class.

The method to which this attribute is applied must satisfy the following criteria:

 * The method must be `public` and not `static`.
 * The name of the method must be a valid [kRPC identifier](#identifiers).
 * The method must be declared in a [kRPC class](#krpcclass).

### Examples

```
[KRPCClass (Service = "EVA")]
public class Flag {
  [KRPCMethod]
  void Remove()
  {
    ...
  }
}
```

## KRPCProperty

This attribute is applied to properties.
This includes static properties in a [kRPC service](#krpcservice), and
non-static properties inside a [kRPC class](#krpcclass)

When this attribute is applied to a method declared in a [kRPC service](#krpcservice), it must satisfy the following criteria:

 * Must be `public static` and have a least one publically accessible getter or setter.
 * The name of the property must be a valid [kRPC identifier](#identifiers).
 * Must be declared inside a [kRPC service](#krpcservice)

When this attribute is applied to a method declared in a [kRPC class](#krpcclass), it must satisfy the following criteria:
 * Must be `public` and not `static`, and have a least one publically accessible getter or setter.
 * The name of the property must be a valid [kRPC identifier](#identifiers).
 * Must be declared inside a [kRPC class](#krpcclass)

### Examples

```
[KRPCClass (Service = "EVA")]
public class Flag {
  [KRPCMethod]
  void Remove()
  {
    ...
  }
}

[KRPCService]
public static class EVA {
  [KRPCProperty]
  Flag LastFlag
  {
    get { ... }
  }
}
```

```
[KRPCClass (Service = "EVA")]
public class Flag {
  [KRPCProperty]
  void Name { get; set; }

  [KRPCProperty]
  void Description { get; set; }
}
```

## Example

The following combines all the previous examples into a single example that
demonstrates the use of all the kRPC attributes.

```
[KRPCService]
public static class EVA {
  [KRPCProcedure]
  public static Flag PlantFlag (string name, string description)
  {
    ...
  }

  [KRPCProperty]
  Flag LastFlag
  {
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

## Identifiers

Everything exposed through the server must have a name that matches the
following.
This includes names of services, names of procedures, etc.

An identifier must start with a letter of the alphabet or number, and this can
be followed by any number of letters, numbers or underscores.

## Serializable Types

A type can only be used as a parameter or return type if the server knows how to serialize it.
The following types are serializable:

 * The C# types `double`, `float`, `int`, `long`, `uint`, `ulong`, `bool`, `string` and `byte[]`
 * Any protocol buffer message type
 * Any [kRPC class](#krpcclass)
