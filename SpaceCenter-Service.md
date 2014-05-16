> Note: this is a work-in-progress, and does not necessarily match what has currently been implemented. However, the [example python script](/djungelorm/krpc/blob/v0.1.0/python/bin/example.py) should be up to date.

The SpaceCenter service provides basic functionality to interact with vessels in Kerbal Space Program. This includes controlling the vessel, managing it's resources, planning maneuver nodes and basic auto-piloting.

> Note: The python client automatically renames properties and procedures to use [snake_case](http://en.wikipedia.org/wiki/Snake_case). For example to get the value of property SpaceCenter.**ActiveVessel** using the python client would look something like:
```python
import krpc
ksp = krpc.connect()
vessel = ksp.space_center.active_vessel
```
Or setting the optional reference frame parameter to the an auto-piloting function:
```python
vessel.auto_pilot.set_rotation(90, 0, reference_frame = ksp.space_center.ReferenceFrame.surface)
```

#### Contents

 * [Global Properties](#global-properties)
 * [Global Procedures](#global-procedures)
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

#### Global Properties

 * _[Vessel](#vessel-objects)_ SpaceCenter.**ActiveVessel**  
   Gets a _[Vessel](#vessel-objects)_ object for the currently active vessel.

 * _double_ SpaceCenter.**UT**  
   Gets the current universal time in seconds.

#### Global Procedures

 * _[CelestialBody](#celestial-body-objects)_ SpaceCenter.**Body** (_string_ name)  
   Gets a _[CelestialBody](#celestial-body-objects)_ object for the planet or moon with the given name.

 * _void_ SpaceCenter.**WarpTo** (_double_ UT, _double_ maxRate = 100000)  
   Warps to the given universal time in seconds.

#### Examples

```python
import krpc

# Connect to the server
conn = krpc.connect()

# Print out the name of the active vessel
vessel = conn.space_center.active_vessel
print vessel.name

# Print out the mass of Kerbin
kerbin = conn.space_center.body('Kerbin')
print kerbin.mass

# Time warp to 1 hour (3600 seconds) from now
conn.space_center.warp_to (conn.space_center.ut + 3600)
```

### Vessel Objects

A _Vessel_ object is used to interact with a vessel in KSP. This includes getting orbital and flight data, manipulating control inputs and managing resources.

#### Properties

 * _string_ Vessel.**Name**  
   Get/set the name of the vessel.

 * _[VesselType](#vesseltype)_ Vessel.**Type**  
   Get/set the type of the vessel.

 * _[VesselSituation](#vesselsituation)_ Vessel.**Situation**  
   Get the situation the vessel is in, for example orbiting or landed.

 * _double_ Vessel.**MET**  
   Get the mission elapsed time in seconds.

 * _[Vessel](#vessel-objects)_ Vessel.**Target**  
   Get/set the current target vessel. Returns null if there is no target. Must be different to the current vessel.

 * _[Orbit](#orbit-objects)_ Vessel.**Orbit**  
   Gets an _[Orbit](#orbit-objects)_ object containing information about the vessel's orbit.

 * _[Control](#control-objects)_ Vessel.**Control**  
   Gets a _[Control](#control-objects)_ object used to manipulate the control inputs, such as pitch/yaw/roll control and RCS for the vessel.

 * _[Resources](#resources-objects)_ Vessel.**Resources**  
   Gets a _[Resources](#resources-objects)_ object, used to get information about resources on the vessel, and manage them. For example moving resources between parts.

#### Methods

 * _[Flight](#flight-objects)_ Vessel.**Flight** (_[ReferenceFrame](#referenceframe)_ referenceFrame = _[ReferenceFrame](#referenceframe)_.Orbital)  
   Gets a _[Flight](#flight-objects)_ object used to get flight telemetry, in the specified reference frame. By default, uses the orbital reference frame.

### Flight Objects

A _Flight_ object is used to get flight telemetry for a vessel. This includes altitude above sea level, the direction the vessel is pointing in and it's velocity.

> Note: To get orbital information for a vessel, such as the apoapsis altitude or inclination, use an _[Orbit](#orbit-objects)_ object obtained via a call to [Vessel](#vessel-objects).**Orbit**.

The information returned by a _Flight_ object is relative to a chosen 'reference frame'. For example, the information returned by a _Flight_ object obtained by a call to Vessel.**Flight**() is relative to the body the vessel is currently orbiting. Alternatively, the information returned by a _Flight_ object obtained by a call to Vessel.**Flight**(ReferenceFrame.Surface) is relative to the body the vessel is currently orbiting, taking into account rotation of the body.

#### Properties

 * _double_ Flight.**GForce**  
   Get the current G force acting on the vessel in ms^2.

 * _double_ Flight.**Altitude**  
   Gets the altitude above sea level in meters.

 * _double_ Flight.**TrueAltitude**  
   Gets the altitude above the surface of the body in meters. When over water, this is the altitude above the sea floor.

 * [_Geometry.Vector3_](#vector-types) Flight.**Velocity**  
   Gets the velocity vector of the vessel, as a [_Geometry.Vector3_](#vector-types) object. The magnitude of the vector is the speed of the vessel in meters per second. The direction of the vector indicates the direction of the vessels motion.

 * _double_ Flight.**Speed**  
   Gets the speed of the vessel in meters per second. This is the magnitude of Flight.**Velocity**.

 * _double_ Flight.**HorizontalSpeed**  
   Gets the horizontal speed of the vessel in meters per second. This is the component of the vessels velocity perpendicular to Flight.**UpDirection**. For example, relative to the surface of the body being orbited, this is the horizontal speed over the body's surface.

 * _double_ Flight.**VerticalSpeed**  
   Gets the vertical speed of the vessel in meters per second. This is the component of the vessels velocity in the direction of Flight.**UpDirection**. For example, relative to the surface of the body being orbited, this is the vertical speed relative to the surface of the body.

 * [_Geometry.Vector3_](#vector-types) Flight.**CenterOfMass**  
   Gets the position of the center of mass of the vessel.

 * [_Geometry.Vector3_](#vector-types) Flight.**Direction**  
   Gets a unit vector indicating the direction that the vessel is pointing in.

 * [_Geometry.Vector3_](#vector-types) Flight.**UpDirection**  
   Gets a unit vector indicating the up direction. This depends on the reference frame for the _Flight_ object. For example, in the orbital reference frame, this is a vector pointing from the center of the body being orbited to the center of mass of vessel. In the surface reference frame, this is a vector perpendicular to the surface of the body underneath the vessel.

 * [_Geometry.Vector3_](#vector-types) Flight.**NorthDirection**  
   Gets a unit vector indicating the direction towards north, in the current
   reference frame. This is perpendicular to Flight.**UpDirection**.

 * _double_ Pitch  
   Gets the pitch angle of the vessel in degrees, between -90&deg; and +90&deg; relative to the horizon.

 * _double_ Heading  
   Gets the heading angle of the vessel in degrees, between 0&deg; and 360&deg; relative to the north direction.

 * _double_ Roll  
   Gets the roll angle of the vessel in degrees, between -180&deg; and +180&deg; relative to the horizon.

 * [_Geometry.Vector3_](#vector-types) Flight.**Prograde**  
   Gets a unit vector pointing in the prograde direction (direction of motion).

 * [_Geometry.Vector3_](#vector-types) Flight.**Retrograde**  
   Gets a unit vector pointing in the retrograde direction.

 * [_Geometry.Vector3_](#vector-types) Flight.**Normal**  
   Gets a unit vector pointing in the direction normal to the orbit.

 * [_Geometry.Vector3_](#vector-types) Flight.**NormalNeg**  
   Gets a unit vector pointing in a direction opposite to Flight.**Normal**.

 * [_Geometry.Vector3_](#vector-types) Flight.**Radial**  
   Gets a unit vector pointing in the radial direction to the orbit.

 * [_Geometry.Vector3_](#vector-types) Flight.**RadialNeg**  
   Gets a unit vector pointing in a direction opposite to Flight.**Radial**.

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

 * _string_ Orbit.**Body**  
   Gets the name of the body around which the object is orbiting.

 * _double_ Orbit.**Apoapsis**  
   Gets the apoapsis of the orbit, in meters from the center of the body being orbited.
   > Note: For the apoapsis altitude reported on the in-game map view, see Orbit.**ApoapsisAltitude** instead.

 * _double_ Orbit.**Periapsis**  
   Gets the periapsis of the orbit, in meters from the center of the body being orbited.
   > Note: For the periapsis altitude reported on the in-game map view, see Orbit.**PeriapsisAltitude** instead.

 * _double_ Orbit.**ApoapsisAltitude**  
   Gets the apoapsis of the orbit in meters above sea level of the body being orbited. This is equal to Orbit.**Apoapsis** minus the equatorial radius of the body.

 * _double_ Orbit.**PeriapsisAltitude**  
   Gets the periapsis of the orbit in meters from the sea level of the body being orbited. This is equal to Orbit.**Periapsis** minus the equatorial radius of the body.

 * _double_ Orbit.**SemiMajorAxis**  
   Gets the semi-major axis of the orbit in meters from the center of the body being orbited.

 * _double_ Orbit.**SemiMajorAxisAltitude**  
   Gets the semi-major axis of the orbit in meters from the sea level of the body.

 * _double_ Orbit.**TimeToApoapsis**  
   Gets the number of seconds until the vessel reaches apoapsis.

 * _double_ Orbit.**TimeToPeriapsis**  
   Gets the number of seconds until the vessel reaches periapsis.

 * _double_ Orbit.**Eccentricity**  
   Gets the eccentricity of the orbit.

 * _double_ Orbit.**Inclination**  
   Gets the inclination of the orbit in degrees.

 * _double_ Orbit.**LongitudeOfAscendingNode**  
   Gets the [longitude of ascending node](http://en.wikipedia.org/wiki/Longitude_of_the_ascending_node) in degrees.

 * _double_ Orbit.**ArgumentOfPeriapsis**  
   Gets the [argument of periapsis](http://en.wikipedia.org/wiki/Argument_of_periapsis) in degrees.

 * _double_ Orbit.**MeanAnomalyAtEpoch**  
   Gets the [mean anomaly at epoch](http://en.wikipedia.org/wiki/Mean_anomaly).

### Control Objects

A _Control_ object is used to manipulate the controls of a vessel. This includes adjusting the throttle, enabling/disabling systems such as SAS and RCS, or altering the direction in which the vessel is pointing.

#### Properties

 * _boolean_ Control.**SAS**  
   True to enable SAS.

 * _boolean_ Control.**RCS**  
   True to enable RCS.

 * _boolean_ Control.**Gear**  
   True to deploy landing gear or legs, False to retract them.

 * _boolean_ Control.**Lights**  
   True to enable lights.

 * _boolean_ Control.**Brakes**  
   True to engage wheel brakes.

 * _double_ Control.**Throttle**  
   A value between 0 and 1, to set the throttle.

 * _double_ Control.**Forward**  
   A value between -1 and 1 controlling forward/reverse movement. Equivalent to the h,n keys.

 * _double_ Control.**Up**  
   A value between -1 and 1 controlling up/down movement. Equivalent to the i,k keys.

 * _double_ Control.**Sideways**  
   A value between -1 and 1 controlling left/right movement. Equivalent to the j,l keys.

 * _double_ Control.**Pitch**  
   A value between -1 and 1 controlling pitch movement. Equivalent to the w,s keys.

 * _double_ Control.**Roll**  
   A value between -1 and 1 controlling roll movement. Equivalent to the q,e keys.

 * _double_ Control.**Yaw**  
   A value between -1 and 1 controlling yaw movement. Equivalent to the a,d keys.

#### Methods

 * _void_ Control.**ActivateNextStage** ()  
   Activates the next stage. Equivalent to pressing the space bar.

 * _boolean_ Control.**GetActionGroup** (_uint16_ group)  
   Returns true if the given action group (a value between 1 and 9 inclusive) is enabled.

 * _boolean_ Control.**SetActionGroup** (_uint16_ group, _boolean_ state)  
   Sets the state of the given action group (a value between 1 and 9 inclusive).

 * _boolean_ Control.**ToggleActionGroup** (_uint16_ group)  
   Toggles the state of the given action group (a value between 1 and 9 inclusive).

 * _[Node](#node-objects)_ Control.**AddNode** (_double_ UT, _double_ prograde = 0, _double_ normal = 0, _double_ radial = 0)  
   Creates a maneuver node at the given univeral time, and returns a _[Node](#node-objects)_ object that can be used to modify it. Optionally sets the magnitude of the delta-v for the maneuver node in the prograde, normal and radial directions.

 * _void_ Control.**RemoveNodes** ()  
   Removes all maneuver nodes.

### Node Objects

Represents a maneuver node.
Created using a Control object.

#### Properties

 * _double_ Node.**Prograde**  
   Gets/sets the magnitude of the delta-v in the prograde direction.

 * _double_ Node.**Normal**  
   Gets/sets the magnitude of the delta-v in the normal direction.

 * _double_ Node.**Radial**  
   Gets/sets the magnitude of the delta-v in the radial direction.

 * _Geometry.Vector3_ Node.**Vector**  
   Gets/sets the vector for the maneuver. The magnitude of the vector is the delta-v in meters per second. The direction of the vector is the direction of the maneuver.

 * _Geometry.Vector3_ Node.**Direction**  
   Gets/sets the direction of the maneuver.

 * _double_ Node.**DeltaV**  
   Gets/sets the delta-v of the maneuver in meters per second.

 * _double_ Node.**UT**  
   Gets/sets the universal time at which the maneuver will occur.

 * _double_ Node.**TimeTo**  
   Gets the time until the maneuver node will be encountered, in seconds.

#### Procedures

 * _void_ Node.**Remove** ()
   Removes the node from the game.

### Resources Objects

#### Properties

 * _Schema.Resources.Names_ Resources.**ResourceNames**  
   Gets a list of resource names that are present for the current vessel.

#### Methods

 * _boolean_ Resources.**HasResource** (_string_ name)  
   Returns true if the vessel can store the given resource.

 * _double_ Resources.**Max** (_string_ name, _uint32_ stage = 0)
   Returns the total amount that can be stored in the vessel, for a given
   resource.
   If stage is non-zero, returns the total amount that can be stored in the
   given stage.

 * _double_ Resources.**Amount** (_string_ name, _uint32_ stage = 0)  
   Returns the amount of a resource that is present in the vessel.
   If stage is non-zero, returns the amount of resource that is present in the
   given stage.

### Celestial Body Objects

Represents a celestial body. Used to get things like the equatorial radius or mass of planets/moon in the solar system.

#### Properties

 * _string_ CelestialBody.**Name**  
   The name of the body.

 * _double_ CelestialBody.**Mass**  
   The mass of the body in kilograms.

 * _double_ CelestialBody.**GravitationalParameter**  
   The [standard gravitational parameter](http://en.wikipedia.org/wiki/Standard_gravitational_parameter) of the body in m^3s^-2.

 * _double_ CelestialBody.**SurfaceGravity**  
   Acceleration due to gravity on the surface in m/s^2.

 * _double_ CelestialBody.**RotationalPeriod**  
   Rotational period of the body in seconds.

 * _double_ CelestialBody.**EquatorialRadius**  
   Equatorial radius of the body in meters.

 * _double_ CelestialBody.**SphereOfInfluence**  
   Radius of the sphere of influence of the body in meters.

 * _[Orbit](#orbit-objects)_ CelestialBody.**Orbit**  
   The orbit of the body.

 * _bool_ CelestialBody.**HasAtmosphere**  
   True if the body has an atmosphere.

 * _double_ CelestialBody.**AtmospherePressure**  
   Pressure of the atmosphere at the surface in kPa.

 * _double_ CelestialBody.**AtmosphereScaleHeight**  
   [Scale height](http://wiki.kerbalspaceprogram.com/wiki/Kerbin#Atmosphere) of the atmosphere in meters.

 * _double_ CelestialBody.**AtmosphereMaxAltitude**  
   Maximum altitude of the atmosphere in meters.

#### Methods

 * _boolean_ Resources.**HasResource** (_string_ name)  
   Returns true if the vessel can store the given resource.

### Auto-Pilot Objects

These objects provide high-level auto-pilot utilities for a given vessel.

#### Methods

 * _void_ AutoPilot.**SetRotation** (_double_ pitch, _double_ heading, _double_ roll = NaN, _[ReferenceFrame](#referenceframe)_ referenceFrame = _[ReferenceFrame](#referenceframe)_.Orbital)  
   Points the vessels UpDirection in the direction of the given pitch and heading angles, and holds it there. Optionally sets the roll angle of the vessel. By default the pitch and heading angle are treated as being in the orbital reference frame. Disengaged when AutoPilot.**ClearHeading** is called.

 * _void_ AutoPilot.**SetDirection** (_[Geometry.Vector3](#vector-types)_ direction, _double_ roll = NaN, _[ReferenceFrame](#referenceframe)_ referenceFrame = _[ReferenceFrame](#referenceframe)_.Orbital)  
   Points the vessels UpDirection along the given vector, and holds it there. Optionally sets the roll angle of the vessel. By default the direction vector is treated as being in the orbital reference frame. Disengaged when AutoPilot.**ClearHeading** is called.

 * _void_ AutoPilot.**ClearHeading** ()  
   Disengage a heading set using a previous call to AutoPilot.**SetRotation** or AutoPilot.**SetDirection**.

### Enumeration Types

#### VesselType

Represents the type of a vessel.

 * Ship
 * Station
 * Lander
 * Probe
 * Rover
 * Base
 * Debris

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

 * Docked
 * Escaping
 * Flying
 * Landed
 * Orbiting
 * PreLaunch
 * Splashed
 * SubOrbital

#### ReferenceFrame
 
 * Orbital
 * Surface
 * Target
 * Maneuver
 * Docking

### Vector Types

3D vectors are represented using _Geometry.Vector3_ objects. The components of the vector can be accessed via the properties x, y and z. For example, in python:

```python
import krpc
p = krpc.space_center.active_vessel.flight().prograde
print p.x, p.y, p.z
```