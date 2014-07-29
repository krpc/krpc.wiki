The following details the changes to the Space Center service in the upcoming version 0.1.4.

#### Space Center

Added:

 * _[Vector](#vectors)_ SpaceCenter.**transform_position** (_[Vector](#geometry-types)_ position, _ReferenceFrame_ from, _ReferenceFrame_ to)  
   Converts a position in reference frame _from_ to the corresponding position in reference frame _to_.

 * _[Vector](#vectors)_ SpaceCenter.**transform_direction** (_[Vector](#vectors)_ direction, _ReferenceFrame_ from, _ReferenceFrame_ to)  
   Converts a direction in reference frame _from_ to the corresponding direction in reference frame _to_.

 * _[Quaternion](#quaternions)_ SpaceCenter.**transform_rotation** (_[Quaternion](#vectors)_ rotation, _ReferenceFrame_ from, _ReferenceFrame_ to)  
   Converts a rotation in reference frame _from_ to the corresponding rotation in reference frame _to_.

 * _[Vector](#vectors)_ SpaceCenter.**transform_velocity** (_Vector_ position, _Vector_ velocity, _ReferenceFrame_ from, _ReferenceFrame_ to)  
   Converts a velocity at the given position in reference frame _from_ to the corresponding velocity in reference frame _to_.
   > Note: The position is required to take into account the angular velocity of the reference frames.

#### Vessel Objects

Added:

 * _double_ Vessel.**mass**  
   Returns the total mass of the vessel (including resources) in kg.

 * _double_ Vessel.**dry_mass**  
   Returns the total mass of the vessel (excluding resources) in kg.

 * _double_ Vessel.**cross_sectional_area**  
   Returns the cross sectional area of the vessel in m^3.
   > Note: This is calculated using [KSP's basic aerodynamic model](http://wiki.kerbalspaceprogram.com/wiki/Atmosphere).

 * _double_ Vessel.**drag_coefficient**  
   Returns the drag coefficient for the vessel. This is a dimensionless quantity.
   > Note: This is calculated using [KSP's basic aerodynamic model](http://wiki.kerbalspaceprogram.com/wiki/Atmosphere).

 * _ReferenceFrame_ Vessel.**reference_frame**  
   Gets the reference frame that is fixed relative to this vessel.
   The origin is at the center of mass of the vessel.
   The y-axis points in the direction the vessel is pointing.
   The x-axis and z-axis point in perpendicular directions out to the side of the vessel.

 * _ReferenceFrame_ Vessel.**non_rotating_reference_frame**  
   Gets the reference frame whose
   origin is at the center of mass of the vessel,
   and whose axes point in an arbitrary but fixed direction.

 * _ReferenceFrame_ Vessel.**orbital_reference_frame**  
   Gets the reference frame relative to the orbit of this vessel.
   The origin is at the center of mass of the vessel.
   The x-axis points normal to the body being orbited (from the center of the body towards the center of mass of the vessel).
   The y-axis points to the north pole of the body being orbited.

 * _ReferenceFrame_ Vessel.**surface_reference_frame**  
   Gets the reference frame relative to the surface of the body being orbited by this vessel.
   The origin is at the center of mass of the vessel.
   The x-axis points normal to the body being orbited (from the center of the body towards the center of mass of the vessel).
   The y-axis points to the north pole of the body being orbited.

 * _[Vector](#vectors)_ Vessel.**position** (_ReferenceFrame_ reference_frame)  
   Returns the position of the center of mass of the vessel in the given reference frame.

 * _[Vector](#vectors)_ Vessel.**velocity** (_ReferenceFrame_ reference_frame)  
   Returns the velocity of the vessel in the given reference frame.

 * _[Quaternion](#quaternions)_ Vessel.**rotation** (_ReferenceFrame_ reference_frame)  
   Returns the rotation of the vessel, as a quaternion, in the given reference frame.

 * _[Vector](#vectors)_ Vessel.**direction** (_ReferenceFrame_ reference_frame)  
   Returns the direction in which the vessel is pointing, as a unit vector, in the given reference frame.

 * _[Vector](#vectors)_ Vessel.**angular_velocity** (_ReferenceFrame_ reference_frame)  
   Returns the angular velocity of the vessel in the given reference frame. The magnitude of the vector is the rotational speed in radians per second, and the direction of the vector indicates the axis of rotation.

Changed:

 * Vessel.**flight**  
   Default value for reference_frame argument is now null, and defaults to using Vessel.**orbital_reference_frame**

Removed:

 * _[Vector](#vectors)_ Vessel.**up_direction**
 * _[Vector](#vectors)_ Vessel.**north_direction**

#### Celestial Body Objects

Added:

 * _double_ CelestialBody.**rotational_speed**  
   Returns the rotational speed of the body in radians per second.

 * _double_ CelestialBody.**atmopshere_density**  
   Returns the density of the atmosphere at mean sea level in kg/m^3.

 * _double_ CelestialBody.**atmopshere_pressure_at** (_double_ altitude)  
   Returns the atmospheric pressure in Pascals at the given altitude above mean sea level in meters.

 * _double_ CelestialBody.**atmopshere_density_at** (_double_ altitude)  
   Returns the density of the atmosphere in kg/m^3 at the given altitude above mean sea level in meters.

 * _ReferenceFrame_ CelestialBody.**reference_frame**  
   Gets the reference frame that is fixed relative to this body.
   The origin is at the center of the body.
   The y-axis points from the center of the body towards the north pole.
   The x-axis points from the center of the body towards the intersection of the prime meridian and equator (the position at 0 degrees longitude, 0 degrees latitude).

 * _ReferenceFrame_ CelestialBody.**non_rotating_reference_frame**  
   Gets the reference frame whose
   origin is at the center of the body,
   and whose axes point in an arbitrary but fixed direction.

 * _ReferenceFrame_ CelestialBody.**orbital_reference_frame**  
   Gets the reference frame relative to the orbit of this body.
   The origin is at the center of the body.
   The x-axis points normal to the body being orbited (from the center of the body being orbited towards the center of this body).
   The y-axis points towards the north pole of the body being orbited.

 * _ReferenceFrame_ CelestialBody.**surface_reference_frame**  
   Gets the reference frame relative to the surface of the body being orbited by this vessel.
   The origin is at the center of the body.
   The x-axis points normal to the body being orbited (from the center of the body being orbited towards the center of this body).
   The y-axis points towards the north pole of the body being orbited.

 * _[Vector](#vectors)_ CelestialBody.**position** (_ReferenceFrame_ reference_frame)  
   Returns the position of the center of the body in the given reference frame.

 * _[Vector](#vectors)_ CelestialBody.**velocity** (_ReferenceFrame_ reference_frame)  
   Returns the velocity of the body in the given reference frame.

 * _[Quaternion](#quaternions)_ CelestialBody.**rotation** (_ReferenceFrame_ reference_frame)  
   Returns the rotation of the body, as a quaternion, in the given reference frame.

 * _[Vector](#vectors)_ CelestialBody.**direction** (_ReferenceFrame_ reference_frame)  
   Returns the direction in which the north pole of the celestial body is pointing, as a unit vector, in the given reference frame.

 * _[Vector](#vectors)_ CelestialBody.**angular_velocity** (_ReferenceFrame_ reference_frame)  
   Returns the angular velocity of the body in the given reference frame. The magnitude of the vector is the rotational speed in radians per second, and the direction of the vector indicates the axis of rotation.

#### Maneuver Node Objects

Added:

 * _ReferenceFrame_ Node.**reference_frame**  
   Gets the reference frame that is fixed relative to this maneuver node.
   The origin is at the position of the maneuver node.
   The y-axis points in the orbit normal direction along the original orbit.
   The z-axis points in the orbit prograde direction along the original orbit.

 * _[Vector](#vectors)_ Node.**position** (_ReferenceFrame_ reference_frame)  
   Returns the position of the maneuver node in the given reference frame.

 * _[Vector](#vectors)_ Node.**direction** (_ReferenceFrame_ reference_frame)  
   Returns the direction of the maneuver node burn in the given reference frame.

 * _[Vector](#vectors)_ Node.**burn_vector** (_ReferenceFrame_ reference_frame)  
   Returns a vector in the specified direction, in the direction of the maneuver node burn with a magnitude equal to the delta-v of the maneuver node burn.

Removed:

 * _[Vector](#vectors)_ Node.**vector**

#### Orbit Objects

Added:

 * _double_ Orbit.**semi_minor_axis**  
   Gets the semi-minor axis of the orbit in meters from the center of the body being orbited.

 * _double_ Orbit.**period**  
   Gets the orbital period in seconds.

 * _double_ Orbit.**mean_anomaly**  
   Gets the [mean anomaly](http://en.wikipedia.org/wiki/Mean_anomaly).

 * _double_ Orbit.**eccentric_anomaly**  
   Gets the [eccentric anomaly](http://en.wikipedia.org/wiki/Eccentric_anomaly).

 * _double_ Orbit.**mean_anomaly_at_epoch**  
   Gets the [mean anomaly at epoch](http://en.wikipedia.org/wiki/Mean_anomaly).

 * _double_ Orbit.**mean_anomaly**  
   Gets the time since the epoch (the point at which the [mean anomaly at epoch was measured](http://en.wikipedia.org/wiki/Mean_anomaly)).

 * _[Vector](#vectors)_ Orbit.**reference_plane_normal**  
   Gets the normal to the reference plane from which the orbits inclination is measured.

 * _[Vector](#vectors)_ Orbit.**reference_plane_direction**  
   Gets the direction in the reference plane from which the orbits longitude of ascending node is measured.

 * _ReferenceFrame_ Orbit.**reference_frame**  
   Gets the reference frame relative to this orbit.
   The origin is at the position of the object in orbit.
   The x-axis points in the north direction of the body being orbited.
   The y-axis points normal to the body being orbited (from the center of the body to the object in orbit).

Changed:

 * _double_ Orbit.**inclination**  
   _double_ Orbit.**longitude_of_ascending_node**  
   _double_ Orbit.**argument_of_periapsis**  
   These properties now return the angle in radians instead of degrees.

Removed:

 * _double_ Orbit.**semi_major_axis_altitude**  
 * _double_ Orbit.**mean_anomaly_at_epoch**  

#### Reference Frame Objects

These objects provide no methods or properties.

#### Control Objects

Added:

 * _List(Node)_ Control.**nodes**  
   Returns a list of all existing maneuver nodes, ordered by time from first to last.

Changed:

 * _Node_ Control.**add_node** (_double_ ut, _double_ prograde = 0, _double_ normal = 0, _double_ radial = 0)  
   UT parameter type changed from _ulong_ to _double_

#### Flight Objects

Added:

 * _[Quaternion](#quaternions)_ Flight.**rotation**  
   Returns the rotation of the vessel, as a quaternion, in the current reference frame.

 * _double_ Flight.**drag**  
   The aerodynamic drag currently acting on the vessel in kg m/s^2.
   > Note: This is calculated using [KSP's basic aerodynamic model](http://wiki.kerbalspaceprogram.com/wiki/Atmosphere).

Changed:

 * Renamed Flight.**true_altitude** to Flight.**mean_altitude**

 * Renamed Flight.**absolute_altitude** to Flight.**surface_altitude**

 * Renamed Flight.**surface_altitude** to Flight.**bedrock_altitude**

Removed:

 * Flight.**up_direction**  

 * Flight.**north_direction**  

#### Auto Pilot Objects

Changed:

 * _void_ AutoPilot.**set_rotation**  
   _void_ AutoPilot.**set_direction**  
   Default value for reference_frame argument is now null, and defaults to using Vessel.**orbital_reference_frame**

#### Vectors

Vectors in 3D space are encoded as a 3-tuple containing the x, y and z components of the vector.

#### Quaternions

Quaternions are encoded as a 4-tuple containing the quaternion's x, y, z and w components.
