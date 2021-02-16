MatterControl can us a conductive pad to automatically calculate the distance between the nozzle and a probe.

What you need to enable:
- 

Using a limit switch as the conductive sensor
- read filter = "x_min: open","conductive: open"
- additional = "x_min: TRIGGERED","conductive: TRIGGERED"

Optional (recommended):
- 

Required features of the firmware:
- G30 must functions correctly on the printer, this is how we collect the level information from the probe


How it works:
