### Simple Auto-Launcher

Launches a 2-stage (solid + LFO) rocket into a roughly circular orbit at 100km.

```python
import krpc
import time

conn = krpc.connect(name='Auto-launch')
vessel = conn.space_center.active_vessel

vessel.control.throttle = 1
vessel.auto_pilot.set_rotation(90, 90)
vessel.control.activate_next_stage()
print 'Liftoff!'

while vessel.resources.amount('SolidFuel', stage=1, cumulative=False) > 0.1:
    pass
vessel.control.activate_next_stage()
print 'Booster stage separated.'

while vessel.flight().altitude < 10000:
    time.sleep(1)

print 'Executing gravity turn.'
vessel.auto_pilot.set_rotation(60, 90)

while vessel.orbit.apoapsis_altitude < 100200:
    pass
vessel.control.throttle = 0

print 'Waiting for circularization burn.'
while vessel.flight().altitude < 70000:
    pass
conn.space_center.warp_to(conn.space_center.ut + vessel.orbit.time_to_apoapsis - 30)
while vessel.orbit.time_to_apoapsis > 15:
    vessel.auto_pilot.set_direction(vessel.flight().prograde)

print 'Performing circularization burn.'
vessel.control.throttle = 1
while vessel.orbit.semi_major_axis_altitude < 100000:
    pass

print 'Program complete.'
vessel.control.throttle = 0
vessel.auto_pilot.disengage()
```
