The SpaceCenter service provides functionality to interact with vessels in Kerbal Space Program. This includes controlling the vessel, managing it's resources, planning maneuver nodes and auto-piloting.

> Note: The python client automatically renames properties and procedures to use [snake_case](http://en.wikipedia.org/wiki/Snake_case). The same naming convention is used below.

### Contents

 * [SpaceCenter Service](#spacecenter-service)
 * [Vessel Objects](#vessel-objects)
 * [Flight Objects](#flight-objects)
 * [Orbit Objects](#orbit-objects)
 * [Control Objects](#control-objects)
 * [Node Objects](#node-objects)
 * [Resources Objects](#resources-objects)
 * [Celestial Body Objects](#celestial-body-objects)
 * [Auto-Pilot Objects](#auto-pilot-objects)
 * [Enumeration Types](#enumeration-types)
  * [VesselType](#vesseltype)
  * [VesselSituation](#vesselsituation)
  * [ReferenceFrame](#referenceframe)
 * [Vector Types](#vector-types)

### SpaceCenter Service

#### Properties

 * _[Vessel](#vessel-objects)_ space_center.**active_vessel**  
   Gets a _[Vessel](#vessel-objects)_ object for the currently active vessel.

 * _List([Vessel](#vessel-objects))_ space_center.**vessels**  
   Gets all vessels in the game, as a list of _[Vessel](#vessel-objects)_ objects.

 * _Dictionary(string,[CelestialBody](#celestial-body-objects))_ space_center.**bodies**  
   Gets all celestial bodies (planets, moons, etc.) in the game, as a dictionary mapping strings to _[CelestialBody](#celestial-body-objects)_ objects.

 * _double_ space_center.**ut**  
   Gets the current universal time in seconds.

 * _double_ space_center.**g**  
   Gets the value of the [gravitational constant](http://en.wikipedia.org/wiki/Gravitational_constant) G, in N(m/kg)^2.

#### Procedures

 * _void_ space_center.**warp_to** (_double_ ut, _double_ max_rate = 100000)  
   Warps to the given universal time in seconds. Uses regular or physical time warp depending on the vessel's situtation. When using physical time warp, warps at at most 2x.

#### Examples

```python
import krpc

# Connect to the server
conn = krpc.connect()

# Print out the name of the active vessel
vessel = conn.space_center.active_vessel
print vessel.name

# Print out the names of all the vessels in the game
for vessel in conn.space_center.vessels:
    print vessel.name

# Print out the mass of Kerbin
kerbin = conn.space_center.bodies['Kerbin']
print kerbin.mass

# Time warp to 1 hour (3600 seconds) from now
conn.space_center.warp_to (conn.space_center.ut + 3600)
```

### Vessel Objects

A _Vessel_ object is used to interact with a vessel in KSP. This includes getting orbital and flight data, manipulating control inputs and managing resources.

#### Properties

 * _string_ Vessel.**name**  
   Get/set the name of the vessel.

 * _[VesselType](#vesseltype)_ Vessel.**type**  
   Get/set the type of the vessel.

 * _[VesselSituation](#vesselsituation)_ Vessel.**situation**  
   Get the situation the vessel is in, for example orbiting or landed.

 * _double_ Vessel.**met**  
   Get the mission elapsed time in seconds.

 * _[Vessel](#vessel-objects)_ Vessel.**target**  
   Get/set the current target vessel. Returns null if there is no target. Must be different to the current vessel.
   > Note: this has not yet been implemented

 * _[Orbit](#orbit-objects)_ Vessel.**orbit**  
   Gets an _[Orbit](#orbit-objects)_ object containing information about the vessel's orbit.

 * _[Control](#control-objects)_ Vessel.**control**  
   Gets a _[Control](#control-objects)_ object used to manipulate the control inputs, such as pitch/yaw/roll control and RCS for the vessel.

 * _[Resources](#resources-objects)_ Vessel.**resources**  
   Gets a _[Resources](#resources-objects)_ object, used to get information about resources on the vessel, and manage them.

 * _[AutoPilot](#auto-pilot-objects)_ Vessel.**auto_pilot**  
   Gets an _[AutoPilot](#auto-pilot-objects)_ object, used to control the vessel via high-level auto-pilot commands.

#### Methods

 * _[Flight](#flight-objects)_ Vessel.**flight** (_[ReferenceFrame](#referenceframe)_ reference_frame = _[ReferenceFrame](#referenceframe)_.Orbital)  
   Gets a _[Flight](#flight-objects)_ object used to get flight telemetry, in the specified reference frame. By default, uses the orbital reference frame.

### Flight Objects

A _Flight_ object is used to get flight telemetry for a vessel. This includes altitude above sea level, the direction the vessel is pointing in and it's velocity.

> Note: To get orbital information for a vessel, such as the apoapsis altitude or inclination, use an _[Orbit](#orbit-objects)_ object obtained via a call to [Vessel](#vessel-objects).**orbit**.

The information returned by a _Flight_ object is relative to a chosen 'reference frame'. For example, the information returned by a _Flight_ object obtained by a call to Vessel.**flight**() is relative to the body the vessel is currently orbiting. Alternatively, the information returned by a _Flight_ object obtained by a call to Vessel.**flight**(ReferenceFrame.surface) is relative to the body the vessel is currently orbiting, taking into account rotation of the body.

#### Properties

 * _double_ Flight.**g_force**  
   Get the current G force acting on the vessel in m/s^2.

 * _double_ Flight.**true_altitude**  
   Gets the altitude above sea level in meters.

 * _double_ Flight.**absolute_altitude**  
   Gets the altitude above the surface of the body or sea level (whichever is closer) in meters.

 * _double_ Flight.**surface_altitude**  
   Gets the altitude above the surface of the body in meters. When over water, this is the altitude above the sea floor.

 * _double_ Flight.**elevation**  
   Gets the elevation of the terrain under the vessel in meters. This is the height of the terrain above sea level, and is negative when the vessel is over the sea.

 * [_Geometry.Vector3_](#vector-types) Flight.**velocity**  
   Gets the velocity vector of the vessel, as a [_Geometry.Vector3_](#vector-types) object. The magnitude of the vector is the speed of the vessel in meters per second. The direction of the vector indicates the direction of the vessels motion.

 * _double_ Flight.**speed**  
   Gets the speed of the vessel in meters per second. This is the magnitude of Flight.**Velocity**.

 * _double_ Flight.**horizontal_speed**  
   Gets the horizontal speed of the vessel in meters per second. This is the component of the vessels velocity perpendicular to Flight.**up_direction**. For example, relative to the surface of the body being orbited, this is the horizontal speed over the body's surface.

 * _double_ Flight.**vertical_speed**  
   Gets the vertical speed of the vessel in meters per second. This is the component of the vessels velocity in the direction of Flight.**up_direction**. For example, relative to the surface of the body being orbited, this is the vertical speed relative to the surface of the body.

 * [_Geometry.Vector3_](#vector-types) Flight.**center_of_mass**  
   Gets the position of the center of mass of the vessel.

 * [_Geometry.Vector3_](#vector-types) Flight.**direction**  
   Gets a unit vector indicating the direction that the vessel is pointing in.

 * [_Geometry.Vector3_](#vector-types) Flight.**up_direction**  
   Gets a unit vector indicating the up direction. This depends on the reference frame for the _Flight_ object. For example, in the orbital reference frame, this is a vector pointing from the center of the body being orbited to the center of mass of vessel. In the surface reference frame, this is a vector perpendicular to the surface of the body underneath the vessel.

 * [_Geometry.Vector3_](#vector-types) Flight.**north_direction**  
   Gets a unit vector indicating the direction towards north, in the current
   reference frame. This is perpendicular to Flight.**up_direction**.

 * _double_ Flight.**pitch**  
   Gets the pitch angle of the vessel in degrees, between -90&deg; and +90&deg; relative to the horizon.

 * _double_ Flight.**heading**  
   Gets the heading angle of the vessel in degrees, between 0&deg; and 360&deg; relative to the north direction.

 * _double_ Flight.**roll**  
   Gets the roll angle of the vessel in degrees, between -180&deg; and +180&deg; relative to the horizon.

 * [_Geometry.Vector3_](#vector-types) Flight.**prograde**  
   Gets a unit vector pointing in the prograde direction (direction of motion).

 * [_Geometry.Vector3_](#vector-types) Flight.**retrograde**  
   Gets a unit vector pointing in the retrograde direction.

 * [_Geometry.Vector3_](#vector-types) Flight.**normal**  
   Gets a unit vector pointing in the direction normal to the orbit.

 * [_Geometry.Vector3_](#vector-types) Flight.**normal_neg**  
   Gets a unit vector pointing in a direction opposite to Flight.**normal**.

 * [_Geometry.Vector3_](#vector-types) Flight.**radial**  
   Gets a unit vector pointing in the radial direction to the orbit.

 * [_Geometry.Vector3_](#vector-types) Flight.**radial_neg**  
   Gets a unit vector pointing in a direction opposite to Flight.**radial**.

#### Examples

##### Getting the orbital speed of a vessel
```python
ksp = krpc.connect()
vessel = ksp.space_center.active_vessel
orbital_speed = vessel.flight().speed
```

##### Getting the vertical speed of a vessel relative to the surface
```python
ksp = krpc.connect()
vessel = ksp.space_center.active_vessel
surface_speed = vessel.flight(ksp.space_center.ReferenceFrame.surface).vertical_speed
```

### Orbit Objects

An _Orbit_ object encapsulate all of the information that describes the orbit of a vessel or celestial body.

#### Properties

 * [_CelestialBody_](#celestial-body-objects) Orbit.**body**  
   Gets the body around which the object is orbiting.

 * _double_ Orbit.**apoapsis**  
   Gets the apoapsis of the orbit, in meters from the center of the body being orbited.
   > Note: For the apoapsis altitude reported on the in-game map view, see Orbit.**apoapsis_altitude** instead.

 * _double_ Orbit.**periapsis**  
   Gets the periapsis of the orbit, in meters from the center of the body being orbited.
   > Note: For the periapsis altitude reported on the in-game map view, see Orbit.**periapsis_altitude** instead.

 * _double_ Orbit.**apoapsis_altitude**  
   Gets the apoapsis of the orbit in meters above sea level of the body being orbited. This is equal to Orbit.**apoapsis** minus the equatorial radius of the body.

 * _double_ Orbit.**periapsis_altitude**  
   Gets the periapsis of the orbit in meters above sea level of the body being orbited. This is equal to Orbit.**periapsis** minus the equatorial radius of the body.

 * _double_ Orbit.**semi_major_axis**  
   Gets the semi-major axis of the orbit in meters from the center of the body being orbited.

 * _double_ Orbit.**semi_major_axis_altitude**  
   Gets the semi-major axis of the orbit in meters above sea level of the body.

 * _double_ Orbit.**radius**  
   Gets the current radius of the orbit in meters. This is the distance between the object in orbit, and the center of the body around which it is orbiting. This value will change over time if the orbit is eliptical.

 * _double_ Orbit.**speed**  
   Gets the current orbital speed of the object in meters per second. This value will change over time if the orbit is eliptical.

 * _double_ Orbit.**time_to_apoapsis**  
   Gets the number of seconds until the object reaches apoapsis.

 * _double_ Orbit.**time_to_periapsis**  
   Gets the number of seconds until the object reaches periapsis.

 * _double_ Orbit.**time_to_soi_change**  
   Gets the number of seconds until the object changes sphere of influence. Returns NaN if the object is not going to change sphere of influence.

 * _double_ Orbit.**eccentricity**  
   Gets the [eccentricity](http://en.wikipedia.org/wiki/Orbital_eccentricity) of the orbit.

 * _double_ Orbit.**inclination**  
   Gets the [inclination](http://en.wikipedia.org/wiki/Orbital_inclination) of the orbit in degrees.

 * _double_ Orbit.**longitude_of_ascending_node**  
   Gets the [longitude of ascending node](http://en.wikipedia.org/wiki/Longitude_of_the_ascending_node) in degrees.

 * _double_ Orbit.**argument_of_periapsis**  
   Gets the [argument of periapsis](http://en.wikipedia.org/wiki/Argument_of_periapsis) in degrees.

 * _double_ Orbit.**mean_anomaly_at_epoch**  
   Gets the [mean anomaly at epoch](http://en.wikipedia.org/wiki/Mean_anomaly).

 * _Orbit_ Orbit.**next_orbit**  
   If the object is going to change sphere of influence in the future, returns the new orbit after the change. Otherwise returns null.

### Control Objects

A _Control_ object is used to manipulate the controls of a vessel. This includes adjusting the throttle, enabling/disabling systems such as SAS and RCS, or altering the direction in which the vessel is pointing.

#### Properties

 * _boolean_ Control.**sas**  
   True to enable SAS.

 * _boolean_ Control.**rcs**  
   True to enable RCS.

 * _boolean_ Control.**gear**  
   True to deploy landing gear or legs, false to retract them.

 * _boolean_ Control.**lights**  
   True to enable lights.

 * _boolean_ Control.**brakes**  
   True to engage wheel brakes.

 * _boolean_ Control.**abort**  
   True to trigger the abort action group.

 * _double_ Control.**throttle**  
   A value between 0 and 1, to set the throttle.

 * _double_ Control.**forward**  
   A value between -1 and 1 controlling forward/reverse movement. Equivalent to the h,n keys.

 * _double_ Control.**up**  
   A value between -1 and 1 controlling up/down movement. Equivalent to the i,k keys.

 * _double_ Control.**sideways**  
   A value between -1 and 1 controlling left/right movement. Equivalent to the j,l keys.

 * _double_ Control.**pitch**  
   A value between -1 and 1 controlling pitch movement. Equivalent to the w,s keys.

 * _double_ Control.**roll**  
   A value between -1 and 1 controlling roll movement. Equivalent to the q,e keys.

 * _double_ Control.**yaw**  
   A value between -1 and 1 controlling yaw movement. Equivalent to the a,d keys.

 * _int_ Control.**current_stage**  
   The current stage of the vessel. Corresponds to the stage number in the in-game UI.

#### Methods

 * _void_ Control.**activate_next_stage** ()  
   Activates the next stage. Equivalent to pressing the space bar in-game.

 * _boolean_ Control.**get_action_group** (_uint16_ group)  
   Returns true if the given action group (a value between 0 and 9 inclusive) is enabled.

 * _boolean_ Control.**set_action_group** (_uint16_ group, _boolean_ state)  
   Sets the state of the given action group (a value between 0 and 9 inclusive).

 * _boolean_ Control.**toggle_action_group** (_uint16_ group)  
   Toggles the state of the given action group (a value between 0 and 9 inclusive).

 * _[Node](#node-objects)_ Control.**add_node** (_double_ ut, _double_ prograde = 0, _double_ normal = 0, _double_ radial = 0)  
   Creates a maneuver node at the given univeral time, and returns a _[Node](#node-objects)_ object that can be used to modify it. Optionally sets the magnitude of the delta-v for the maneuver node in the prograde, normal and radial directions.

 * _void_ Control.**remove_nodes** ()  
   Removes all maneuver nodes.

### Node Objects

Represents a maneuver node. Can be created using [Control](#control-objects).**add_node**.

#### Properties

 * _double_ Node.**prograde**  
   Gets/sets the magnitude of the delta-v in the prograde direction.

 * _double_ Node.**normal**  
   Gets/sets the magnitude of the delta-v in the normal direction.

 * _double_ Node.**radial**  
   Gets/sets the magnitude of the delta-v in the radial direction.

 * _Geometry.Vector3_ Node.**vector**  
   Gets the burn vector for the maneuver, in the maneuver reference frame. The magnitude of the vector is the delta-v in meters per second. The direction of the vector is the direction of the burn.

 * _double_ Node.**delta_v**  
   Gets/sets the delta-v of the maneuver in meters per second.

 * _double_ Node.**ut**  
   Gets/sets the universal time at which the maneuver will occur.

 * _double_ Node.**time_to**  
   Gets the time until the maneuver node will be encountered, in seconds.

 * _[Orbit](#orbit-objects)_ Node.**orbit**  
   Gets the orbit that would result from executing the maneuver node.

#### Procedures

 * _void_ Node.**remove** ()  
   Removes the node from the game.

### Resources Objects

#### Properties

 * _List(string)_ Resources.**names**  
   Gets a list of resource names that are present for the current vessel.

#### Methods

 * _boolean_ Resources.**has_resource** (_string_ name)  
   Returns true if the vessel can store the given resource.

 * _double_ Resources.**max** (_string_ name, _int32_ stage = -1, _boolean_ cumulative = true)
   Returns the total amount that can be stored in the vessel, for a given resource. If stage is non-negative, returns the total amount that can be stored in the given stage, and all subsequent stages. If cumulative is false, returns the total amount that can be stored in just the specified stage.

 * _double_ Resources.**amount** (_string_ name, _int32_ stage = -1, _boolean_ cumulative = true)  
   Returns the total amount of a resource that is present in the vessel. If stage is non-negative, returns the total amount of resource that is present in the given stage, and all subsequent stages. If cumulative is false, returns the total amount that is present in just the specified stage.

#### Examples
 

```python
#examples using "Kerbal X" Stock rocket
# Get total amount of liquid fuel in craft at the moment. (similar to resource box)
resources.amount("LiquidFuel", -1, cumulative=False)
# or 
resources.amount("LiquidFuel", 8, cumulative=True)
  
# Get amount of liquid fuel that would be jettisoned if changing from stage 5
resources.amount("LiquidFuel", 5, cumulative=False)
  
# Get amount of liquid fuel remaining from stage 5 through stage 0
resources.amount("LiquidFuel", 5, cumulative=True)
```
#### Comparison of output values of resources for "Kerbal X"
|stage|stage only|cumulative|  
|-----|----------|----------|  
|-1|8280|8280|  
|0|0|0|  
|1|0|0|  
|2|720|720|  
|3|0|720|
|4|4320|5040|  
|5|1080|6120|  
|6|1080|7200|  
|7|1080|8280|  
|8|0|8280|  


### Celestial Body Objects

Represents a celestial body. Used to get things like the equatorial radius, orbital characteristics or mass of planets/moons.

#### Properties

 * _string_ CelestialBody.**name**  
   Gets the name of the body.

 * _List(CelestialBody)_ CelestialBody.**satellites**  
   Gets a list of celestial bodies that are in orbit around the celestial body. For example, the moons of a planet.

 * _double_ CelestialBody.**mass**  
   Gets the mass of the body in kilograms.

 * _double_ CelestialBody.**gravitational_parameter**  
   Gets the [standard gravitational parameter](http://en.wikipedia.org/wiki/Standard_gravitational_parameter) of the body in m^3s^-2.

 * _double_ CelestialBody.**surface_gravity**  
   Gets the acceleration due to gravity on the surface in m/s^2.

 * _double_ CelestialBody.**rotational_period**  
   Gets the rotational period of the body in seconds.

 * _double_ CelestialBody.**equatorial_radius**  
   Gets the equatorial radius of the body in meters.

 * _double_ CelestialBody.**sphere_of_influence**  
   Gets the radius of the sphere of influence of the body in meters.

 * _[Orbit](#orbit-objects)_ CelestialBody.**orbit**  
   Gets the orbit of the body.

 * _bool_ CelestialBody.**has_atmosphere**  
   Returns true if the body has an atmosphere.

 * _double_ CelestialBody.**atmosphere_pressure**  
   Gets the pressure of the atmosphere at sea level in Pascals.

 * _double_ CelestialBody.**atmosphere_scale_height**  
   Gets the [scale height](http://wiki.kerbalspaceprogram.com/wiki/Kerbin#Atmosphere) of the atmosphere in meters.

 * _double_ CelestialBody.**atmosphere_max_altitude**  
   Gets the maximum altitude of the atmosphere in meters.

### Auto-Pilot Objects

These objects provide high-level auto-pilot utilities for a given vessel.

#### Methods

 * _void_ AutoPilot.**set_rotation** (_double_ pitch, _double_ heading, _double_ roll = NaN, _[ReferenceFrame](#referenceframe)_ reference_frame = _[ReferenceFrame](#referenceframe)_.orbital)  
   Points the vessels Vessel.**up_direction** in the direction of the given pitch and heading angles, and holds it there. Optionally sets the roll angle of the vessel. By default the pitch and heading angle are treated as being in the orbital reference frame. Disengaged when AutoPilot.**disengage** is called.

 * _void_ AutoPilot.**set_direction** (_[Geometry.Vector3](#vector-types)_ direction, _double_ roll = NaN, _[ReferenceFrame](#referenceframe)_ reference_frame = _[ReferenceFrame](#referenceframe)_.orbital)  
   Points the vessels Vessel.**up_direction** along the given vector, and holds it there. Optionally sets the roll angle of the vessel. By default the direction vector is treated as being in the orbital reference frame. Disengaged when AutoPilot.**disengage** is called.

 * _void_ AutoPilot.**disengage** ()  
   Disengage a heading set using a previous call to AutoPilot.**set_rotation** or AutoPilot.**set_direction**.

#### Properties

 * _double_ AutoPilot.**error**  
   Gets the error, in degrees, between the direction the ship has been asked to point in and the actual direction it is pointing in.

### Enumeration Types

#### VesselType

Represents the type of a vessel.

 * ship
 * station
 * lander
 * probe
 * rover
 * base
 * debris

##### Example

```python
# Check if the active vessel is a station:
if ksp.space_center.active_vessel.type == krpc.space_center.VesselType.station:
    print 'It is a station'
else:
    print 'It is NOT a station'
```

#### VesselSituation

Represents the situation that a vessel is in.

 * docked
 * escaping
 * flying
 * landed
 * orbiting
 * pre_launch
 * splashed
 * sub_orbital

#### ReferenceFrame

 * orbital
 * surface
 * target
 * maneuver
 * docking

### Vector Types

3D vectors are represented using _Geometry.Vector3_ objects. The components of the vector can be accessed via the properties x, y and z. For example, in python:

```python
import krpc
p = krpc.space_center.active_vessel.flight().prograde
print p.x, p.y, p.z
```
