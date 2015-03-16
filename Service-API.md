Third party mods can add functionality to kRPC using the _Service API_. This is done by adding C# attributes (defined in `KRPC.Service.Attributes`) to your own C# classes, methods and properties to make them visible through the server. When the kRPC server starts, it scans all loaded assemblies looking for classes, methods and properties with these attributes.

 1. [Introductory Example](#introductory-example)
 2. [Attributes](#attributes)
    1. [KRPCService](#krpcservice)
    2. [KRPCProcedure](#krpcprocedure)
    3. [KRPCClass](#krpcclass)
    4. [KRPCMethod](#krpcmethod)
    5. [KRPCProperty](#krpcproperty)
    6. [KRPCEnum](#krpcenum)
 3. [Identifiers](#identifiers)
 4. [Serializable Types](#serializable-types)
 5. [Further Examples](#further-examples)

### Introductory Example

The following example implements a service that can control the throttle and staging of the active vessel:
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
conn = krpc.connect()
conn.launch_control.throttle = 1
conn.launch_control.activate_stage()
```

### Attributes

The following descibes the C# attributes that can be used to add functionality to the kRPC server.

#### KRPCService

This attribute is applied to a static class, to indicate that all methods, properties and classes declared within are part of the the same service. The name of the service is either set to the name of the class, or the `Name` parameter of the attribute (if present). Multiple services with the same name can be declared, as long the classes, procedures and methods they contain are unique. The services will be merged to appear as a single service on the server.

The type to which this attribute is applied must satisfy the following criteria:

 * The type must be a class.
 * The class must be `public static`.
 * The name of the class (or the `Name` parameter) must be a valid [kRPC identifier](#identifiers).
 * The class must not be declared within another class that has the `KRPCService` attribute.

Services can be configured to run in specific game scenes. By default, a service is available in all scenes. Scenes include the Space Center (when viewing the buildings at KSC), flight, the tracking station and the editor (VAB and SPH).

##### Examples

 * Declare a service called `EVA`:
   ```cs
   [KRPCService]
   public static class EVA {
       ...
   }
   ```

 * Declare a serivce called `MyEVAService` (different to the name of the C# class):
   ```cs
   [KRPCService (Name = "MyEVAService")]
   public static class EVA {
       ...
   }
   ```

 * Declare a serivce called `FlightTools` that is only available during the `Flight` game scene:
   ```cs
   [KRPCService (GameScene = GameScene.Flight)]
   public static class FlightTools {
       ...
   }
   ```

#### KRPCProcedure

This attribute is applied to static methods, to add them to the server as procedures.

The method to which this attribute is applied must satisfy the following criteria:

 * The method must be `public static`.
 * The name of the method must be a valid [kRPC identifier](#identifiers).
 * The method must be declared inside a class that is a [kRPC service](#krpcservice).
 * The parameter types and return type must be [types that kRPC knows how to serialize](#serializable-types).
 * Parameters can have default arguments.

##### Examples

 * The following defines a service called `EVA` with a `PlantFlag` procedure that takes a name and an optional description, and returns a `Flag` object.

   ```cs
   [KRPCService]
   public static class EVA {
       [KRPCProcedure]
       public static Flag PlantFlag (string name, string description = "")
       {
           ...
       }
   }
   ```

   This could be called from a python client as follows:

   ```python
   import krpc
   conn = krpc.connect()
   flag = conn.eva.plat_flag('Landing Site', 'One small step for Kerbal-kind')
   ```

#### KRPCClass

This attribute is applied to non-static classes. It adds the class to the server, so that references to instances of the class can be passed between client and server.

A kRPC class must be part of a service, just like a kRPC procedure. However, it would be restrictive if the class had to be declared as a nested class inside a class with the KRPCService attribute. Therefore, a kRPC class can be declared outside of any service if it has the `Service` parameter set to the name of the service that it is part of. Also, the service that the `Service` parameter refers to does not have to exist. If it does not exist, a service with the given name is created.

The class to which this attribute is applied must satisfy the following criteria:

 * The class must be `public` and not `static`.
 * The name of the class must be a valid [kRPC identifier](#identifiers).
 * The class must either be declared inside a class that is a [kRPC service](#krpcservice), or have it's `Service` parameter set to the name of the service it is part of.

##### Examples

 * Declare a class called `Flag` in the `EVA` service:

   ```cs
   [KRPCService]
   public static class EVA {
       [KRPCClass]
       public class Flag {
           ...
       }
   }
   ```

 * Declare a class called `Flag`, without nested the C# class in a service class:

   ```cs
   [KRPCClass (Service = "EVA")]
   public class Flag {
       ...
   }
   ```

#### KRPCMethod

This attribute is applied to non-static methods inside a [kRPC class](#krpcclass). This allows a client to call methods on an instance of a class. This attribute works similarly to KRPCProcedure, but is applied to non-static methods.

The method to which this attribute is applied must satisfy the following criteria:

 * The method must be `public` and not `static`.
 * The name of the method must be a valid [kRPC identifier](#identifiers).
 * The method must be declared in a [kRPC class](#krpcclass).
 * The parameter types and return type must be [types that kRPC can serialized](#serializable-types).
 * Parameters can have default arguments.

##### Examples

 * Declare a `Remove` method in the `Flag` class:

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

#### KRPCProperty

This attribute is applied to class properties, and comes in two flavors:

 1. Applied to static properties in a [kRPC service](#krpcservice). In this case, the property must satisfy the following criteria:
    * Must be `public static` and have a least one publicly accessible getter or setter.
    * The name of the property must be a valid [kRPC identifier](#identifiers).
    * Must be declared inside a [kRPC service](#krpcservice).
 2. Applied to non-static properties in a [kRPC class](#krpcclass). In this case, the property must satisfy the following criteria:
    * Must be `public` and not `static`, and have a least one publicly accessible getter or setter.
    * The name of the property must be a valid [kRPC identifier](#identifiers).
    * Must be declared inside a [kRPC class](#krpcclass).

##### Examples

 * Applied to a static property in a service:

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

   This property could be accessed from a python client as follows:

   ```python
   import krpc
   conn = krpc.connect()
   flag = conn.eva.last_flag
   ```

 * Applied to a non-static property in a class:

   ```cs
   [KRPCClass (Service = "EVA")]
   public class Flag {
       [KRPCProperty]
       public void Name { get; set; }

       [KRPCProperty]
       public void Description { get; set; }
   }
   ```

#### KRPCEnum

This attribute is applied to enumeration types. It adds the enumeration and its permissible values to the server. This attribute works similarly to KRPCClass, but is applied to enumeration types.

A kRPC enumeration must be part of a service, just like a kRPC class. Similarly to a kRPC class, a kRPC enumeration can be declared outside of a service if it has the `Service` parameter set to the name of the service that it is part of.

The enumeration type to which this attribute is applied must satisfy the following criteria:

 * The enumeration must be `public`.
 * The name of the enumeration must be a valid [kRPC identifier](#identifiers).
 * The enumeration must either be declared inside a class that is a [kRPC service](#krpcservice), or have it's `Service` parameter set to the name of the service it is part of.
 * The underlying C# type must be an `int`.

##### Examples

 * Declare an enumeration type with two values:

   ```csharp
   [KRPCEnum (Service = "EVA")]
   public enum FlagState {
       Raised,
       Lowered
   }
   ```

   This can be used from a python client as follows:
   ```python
   import krpc
   conn = krpc.connect()
   state = conn.eva.FlagState.lowered
   ```

### Identifiers

An identifier must only contain alphanumeric characters and underscores. An identifier must not start with an underscore. Identifiers should follow [CamelCase](http://en.wikipedia.org/wiki/CamelCase) capitalization conventions.

> Note: Although underscores are permitted, they should be avoided as they are used for internal name mangling.

### Serializable Types

A type can only be used as a parameter or return type if kRPC knows how to serialize it. The following types are serializable:

 * The C# types `double`, `float`, `int`, `long`, `uint`, `ulong`, `bool`, `string` and `byte[]`
 * Any protocol buffer message type
 * Any [kRPC class](#krpcclass)
 * Any [kRPC enumeration](#krpcenum)
 * Collections of serializable types:
   * `System.Collections.Generic.IList<T>` where `T` is a serializable type
   * `System.Collections.Generic.IDictionary<K,V>` where `K` is one of `int`, `long`, `uint`, `ulong`, `bool` or `string` and `V` is a serializable type
   * `System.Collections.HashSet<V>` where `V` is a serializable type
 * Return types can be `void`

### Further Examples

See the [SpaceCenter service](SpaceCenter-Service) implementation for more extensive examples:  
https://github.com/djungelorm/krpc/tree/latest-version/src/kRPCSpaceCenter/Services
