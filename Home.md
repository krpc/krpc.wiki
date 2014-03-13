# Introduction

kRPC provides a collection of Services, each of which contains procedures,
properties, classes and methods.
The main service, called [SpaceCenter](#spacecenter-service), provides lots of properties and classes
for interacting with stock game objects.
Before any of this functionailty can be used, your script needs to connect to
the server.

For example, in python:

```python
import krpc
conn = krpc.connect(name='My awesome script')
```

The `conn` object can then be used to run procedures.
For example, the following prints the altitude of the active vessel:

```python
import krpc
conn = krpc.connect(name='My awesome script')
vessel = conn.SpaceCenter.ActiveVessel
print vessel.OrbitalFlight.Altitude
```

# SpaceCenter Service

The SpaceCenter service provides a set properties and classes for interacting
with stock objects in the game.
This includes controlling the active vessel, getting orbital and flight data for
a vessel, managing a vessels resources, basic autopiloting utilities, and
editing maneover nodes.

## Properties

 * ActiveVessel

   A [Vessel](#vessel-objects) object for the currently active vessel. Setting this property will
   change the active vessel.

 * UT

   The current universal time in seconds.

## Procedures

 * WarpTo (uint64 UT)

   Warp to the given universal time in seconds.

## Vessel Objects

Vessel objects encapsulate everything to do with a vessel.
This includes getting orbital and flight data, manipulating control inputs and
managing resources.

### Properties

 * OrbitalFlight

   A [Flight](#flight-objects) object used to get flight telemetry, in the orbital reference frame.

 * SurfaceFlight

   A [Flight](#flight-objects) object used to get flight telemetry, in the surface reference frame.

 * TargetFlight

   A [Flight](#flight-objects) object used to get flight telemetry, relative to the current target vessel.

 * Target

   The current target vessel, or null if there is no target. Must be different to the current vessel.

 * Orbit

   An [Orbit](#orbit-objects) object used to get orbital data. This data is in world coordinates, independent of reference frame.

 * Control

   A [Control](#control-objects) object used to manipulate the control inputs, such as
   pitch/yaw/roll control and RCS for the vessel.

 * Resources

   A `[Resources](#resources-objects) object, used to get information about resources on the vessel,
   and manage them. For example moving resources between parts.

 * Parts

   A [Parts](#parts-objects) object, used to get information about individual parts on a vessel.

## Flight Objects

These objects are used to query flight telemetry for a vessel such as altitude, heading and velocity.
Flight telemetry has a _reference frame_.
This is the object to which the data is relative.
For example, in the surface reference frame, the velocity is relative to the
surface of the body you are orbiting.
This takes into account, for example, the rotation of the body.
In the orbital reference frame, velocities are in _world coordinates_, relative to the Kerbol system.

### Properties

 * Altitude

   Altitude above sea level in meters.

 * TrueAltitude

   Altitude above the surface of the body in meters.

 * Velocity

   The velocity vector of the vessel.
   The magnitude of this vector is the speed in meter per second, and its
   direction indicates the direction of movement.

 * Speed

   Speed in meters per second.
   This is the magnitude of Velocity.

 * HorizontalSpeed

   The horizontal speed in meters per second.
   This is the speed relative to a vector perpendicular to the UpDirection property.
   For example, in the surface reference frame, this is the horizontal speed of
   the vessel over the surface of the body you are orbiting, and takes into
   account the rotation of the body.

 * VerticalSpeed

   The vertical speed in meters per second.
   This is the speed relative to the UpDirection property.
   For example, in the surface reference frame, this is the vertical speed
   relative to the surface of the body you are orbiting.
   In the orbital reference frame, this is equal to the vertical speed relative
   to sea level.

 * CenterOfMass

   The position of the center of mass, in world coordinates.

 * Direction

   A unit vector indicating the direction that the vessel is pointing in.

 * UpDirection

   A unit vector indicating the up direction.
   This depends on the the reference frame.
   For example, in the orbital reference frame, this points from the center of the body to the vessel.
   In the surface reference frame, this is in a direction pointing away from the surface underneath the vessel.

 * NorthDirection

   Direction towards north in the current reference frame.
   This is perpendicular to UpDirection.

 * Pitch

   Pitch angle of the vessel in degrees, relative to the horizon.

 * Heading

   Heading angle of the vessel in degrees, relative to north.

 * Roll

   Roll angle of the vessel in degrees, relative to the horizon.

### Examples

#### Getting the orbital speed of a vessel
```
ksp = krpc.connect()
vessel = ksp.SpaceCenter.ActiveVessel
orbital_speed = vessel.OrbitalFlight.Speed
```

#### Getting the vertical speed of a vessel relative to the surface
```
ksp = krpc.connect()
vessel = ksp.SpaceCenter.ActiveVessel
surface_speed = vessel.SurfaceFlight.VerticalSpeed
```

## Orbit Objects

These objects encapsulate all of the information that describes the orbit of
some object, such as a vessel or a celestial body.

### Properties

 * Body

   The name of the body around which the object is orbiting.

 * Apoapsis

   The apoapsis of the orbit in meters from the center of the body.

 * Periapsis

   The periapsis of the orbit in meters from the center of the body.

 * ApoapsisAltitude

   The apoapsis of the orbit in meters from the sea level of the body.
   This is equal to Apoapsis minus the equatorial radius of the body.

 * PeriapsisAltitude

   The periapsis of the orbit in meters from the sea level of the body.
   This is equal to Periapsis minus the equatorial radius of the body.

 * TimeToApoapsis

   Number of seconds until the vessel reaches apoapsis.

 * TimeToPeriapsis

   Number of seconds until the vessel reaches periapsis.

 * Eccentricity

   The eccentricity of the orbit.

 * Inclination

   The inclination of the orbit in degrees.

 * LongitudeOfAscendingNode

   The longitude of ascending node.

 * ArgumentOfPeriapsis

   Argument of periapsis.

 * MeanAnomalyAtEpoch

   Mean anomaly at epoch.

 * Prograde

   A unit vector pointing in the prograde direction (direction of motion).

 * Retrograde

   A unit vector pointing in the retrograde direction (opposite to the direction of motion).

 * Normal

   A unit vector pointing in the normal direction to the orbit.

 * NormalNeg

   Opposite of Normal

 * Radial

   A unit vector pointing in the radial direction to the orbit.

 * RadialNeg

   Opposite of Radial

## Control Objects

### Properties

 * SAS

   True to enable SAS.

 * RCS

   True to enable RCS.

 * Gear

   True to deploy landing gear or legs, False to retract them.

 * Lights

   True to enable lights.

 * Brakes

   True to engage wheel brakes.

 * Throttle

   A value between 0 and 1, to set the throttle.

 * Forward

   A value between -1 and 1 controlling forward/reverse movement. Equivalent to the h,n keys.

 * Up

   A value between -1 and 1 controlling up/down movement. Equivalent to the i,k keys.

 * Sideways

   A value between -1 and 1 controlling left/right movement. Equivalent to the j,l keys.

 * Pitch

   A value between -1 and 1 controlling pitch movement. Equivalent to the w,s keys.

 * Roll

   A value between -1 and 1 controlling roll movement. Equivalent to the q,e keys.

 * Yaw

   A value between -1 and 1 controlling yaw movement. Equivalent to the a,d keys.

### Methods

 * ActivateNextStage ()

   Activate the next stage.

 * GetActionGroup (uint16 grp)

   Returns True if the given action group (a value between 1 and 9 inclusive) is enabled.

 * SetActionGroup (uint16 grp, boolean value)

   Set the state of the given action group (a value between 1 and 9 inclusive).

 * AddNode (uint64 UT)

   Create a manoever node at the given univeral time, and return a Node object.

## Resources Objects

TODO

## Parts Objects

TODO

## Body Objects

TODO

Represents a celestial body. Used to get things like the equatorial radius or
mass of bodies in the Kerbol system.

TODO

## Node Objects

Represents a manoever node.
Created using a Control object.

TODOWelcome to the krpc wiki!