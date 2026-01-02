# UPS Status

sensor.server_ups_status_data

Detection logic: OL to OB

## Alternative Approach (More Robust)

Group together binary UPS sensors

## Helper Sensor 

Power outage Boolean

input_boolean.power_outage

## Additional Helper Sensors

- Power outage started (log time of state switch)
- Power outage duration (calculate time from outage start to now) 
- Power outage ended (log time to state switch OB -> OL) 
- 