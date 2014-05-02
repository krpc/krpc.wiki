### Simple Auto-Launcher

Launches a 2-stage (solid + LFO) rocket into a roughly circular orbit at 100km.

```python
import krpc
import time

conn = krpc.connect(name='Auto-launch')
vessel = conn.space_center.active_vessel

vessel.control.throttle = 1
vessel.auto_pilot.set_rotation(conn.space_center.ReferenceFrame.surface, 90, 90)
vessel.control.activate_next_stage()
print 'Liftoff!'

while vessel.resources.amount('SolidFuel', stage=1) > 0.1:
    pass
vessel.control.activate_next_stage()
print 'Stage 1 separated.'

while vessel.flight().altitude < 10000:
    time.sleep(1)

vessel.auto_pilot.set_rotation(conn.space_center.ReferenceFrame.surface, 60, 90)
print 'Executing gravity turn.'

while vessel.orbit.apoapsis_altitude < 100200:
    pass

vessel.control.throttle = 0
print 'Waiting for circularization burn.'

while vessel.orbit.time_to_apoapsis > 15:
    vessel.auto_pilot.set_direction(conn.space_center.ReferenceFrame.surface, vessel.orbit.prograde)
vessel.control.throttle = 1
print 'Performing circularization burn.'

while vessel.orbit.periapsis_altitude < 99500:
    pass

vessel.control.throttle = 0
vessel.auto_pilot.disengage()
```
