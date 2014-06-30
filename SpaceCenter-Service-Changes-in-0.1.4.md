The following details the changes to the Space Center service in the upcoming version 0.1.4.

#### Space Center

Added:

 * _[Vector](#geometry-types)_ SpaceCenter.**transform_position** (_[Vector](#geometry-types)_ position, _ReferenceFrame_ from, _ReferenceFrame_ to)  
   Converts a position in reference frame _from_ to the corresponding position in reference frame _to_.

 * _[Vector](#geometry-types)_ SpaceCenter.**transform_direction** (_[Vector](#geometry-types)_ _direction_, _ReferenceFrame_ from, _ReferenceFrame_ to)  
   Converts a direction in reference frame _from_ to the corresponding direction in reference frame _to_.

 * _[Quaternion](#geometry-types)_ SpaceCenter.**transform_rotation** (_[Quaternion](#geometry-types)_ _rotation_, ReferenceFrame _from_, ReferenceFrame _to_)  
   Converts a rotation in reference frame _from_ to the corresponding rotation in reference frame _to_.

 * _[Vector](#geometry-types)_ SpaceCenter.**transform_velocity** (Vector _velocity_, ReferenceFrame _from_, ReferenceFrame _to_)  
   Converts a velocity in reference frame _from_ to the corresponding velocity in reference frame _to_.

 * _(double,double)_ SpaceCenter.**get_pitch_heading** (Vector _direction_)  
   Returns the pitch and heading (in degrees) for the given direction.
   TODO: needs refactoring

#### Vessel Objects

Added:

 * _ReferenceFrame_ Vessel.**reference_frame**  
   Gets the reference frame that is fixed relative to this vessel.
   The origin is at the center of mass of the vessel.
   The y-axis points in the direction the vessel is pointing.
   The z-axis points to the side of the vessel.

 * _ReferenceFrame_ Vessel.**non_rotating_reference_frame**  
   Gets the reference frame whose
   origin is at the center of mass of the vessel,
   and whose axes point in an arbitrary but fixed direction.

 * _ReferenceFrame_ Vessel.**orbital_reference_frame**  
   Gets the reference frame relative to the orbit of this vessel.
   The origin is at the center of mass of the vessel.
   The y-axis points normal to the body being orbited (from the center of the body towards the center of mass of the vessel).
   The z-axis points to the north pole of the body being orbited.

 * _ReferenceFrame_ Vessel.**surface_reference_frame**  
   Gets the reference frame relative to the surface of the body being orbited by this vessel.
   The origin is at the center of mass of the vessel.
   The y-axis points normal to the body being orbited (from the center of the body towards the center of mass of the vessel).
   The z-axis points to the north pole of the body being orbited.

 * _ReferenceFrame_ Vessel.**position** (ReferenceFrame reference_frame)  
   Returns the position of the center of mass of the vessel in the given reference frame.

Removed:
 * _[Vector](#geometry-types)_ Vessel.**up_direction**
 * _[Vector](#geometry-types)_ Vessel.**north_direction**

#### Celestial Body Objects

Added:

 * _double_ CelestialBody.**rotational_speed**  
   Returns the rotational speed of the body in radians per second

 * _ReferenceFrame_ CelestialBody.**reference_frame**  
   Gets the reference frame that is fixed relative to this body.
   The origin is at the center of the body.
   The y-axis points from the center of the body towards the north pole.
   The z-axis points from the center of the body towards the intersection of the prime meridian and equator (the position at 0 degrees longitude, 0 degrees latitude).

 * _ReferenceFrame_ CelestialBody.**non_rotating_reference_frame**  
   Gets the reference frame whose
   origin is at the center of the body,
   and whose axes point in an arbitrary but fixed direction.

 * _ReferenceFrame_ CelestialBody.**orbital_reference_frame**  
   Gets the reference frame relative to the orbit of this body.
   The origin is at the center of the body.
   The y-axis points normal to the body being orbited (from the center of the body being orbited towards the center of this body).
   The z-axis points towards the north pole of the body being orbited.

 * _ReferenceFrame_ CelestialBody.**surface_reference_frame**  
   Gets the reference frame relative to the surface of the body being orbited by this vessel.
   The origin is at the center of the body.
   The y-axis points normal to the body being orbited (from the center of the body being orbited towards the center of this body).
   The z-axis points towards the north pole of the body being orbited.

 * _[Vector](#geometry-types)_ CelestialBody.**position** (_ReferenceFrame_ reference_frame)  
   Returns the position of the center of the body in the given reference frame.

#### Maneuver Node Objects

Added:

 * _ReferenceFrame_ Node.**reference_frame**  
   Gets the reference frame that is fixed relative to this maneuver node.
   The origin is at the position of the maneuver node.
   The y-axis points in the orbit normal direction along the original orbit.
   The z-axis points in the orbit prograde direction along the original orbit.

 * _[Vector](#geometry-types)_ Node.**position** (_ReferenceFrame_ reference_frame)  
   Returns the position of the maneuver node in the given reference frame.

#### Orbit Objects

Added:

 * _double_ Orbit.**semi_minor_axis**  
   Gets the semi-minor axis of the orbit in meters from the center of the body being orbited.

 * _double_ Orbit.**mean_anomaly**  
   Gets the [mean anomaly](http://en.wikipedia.org/wiki/Mean_anomaly).

 * _double_ Orbit.**eccentric_anomaly**  
   Gets the [eccentric anomaly](http://en.wikipedia.org/wiki/Eccentric_anomaly).

 * _[Vector](#geometry-types)_ Orbit.**reference_plane_normal**  
   Gets the normal to the reference plane from which the orbits inclination is measured.

 * _[Vector](#geometry-types)_ Orbit.**reference_plane_direction**  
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

#### Geometry Types

_Vector_ is a 3-tuple containing the x, y and z components of the vector.
_Quaternion_ is a 4-tuple containing the x, y, z and w components of the quaternion.

#### TODO

Add Object.**velocity** (_ReferenceFrame_ reference_frame)
