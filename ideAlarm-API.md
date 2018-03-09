## About the API
For basic usage you can interact with ideAlarm (e.g. arming and disarming) using the openHAB GUI or by scripts using the openHAB items that you have created for each alarm zone. You can also make scripts trigger on the change of of the openHAB items that you've created for each zone.

ideAlarm aims to make it easier for you to develop scripts by exposing definitions from a the ideAlarm module.  Those definitions can be imported into your ordinary jython scripts allowing you to interact with ideAlarm using the functions described on this page.

## Preparations
Before you can use the ideAlarm definitions in your scripts, you need to import the ideAlarm module by inserting a single line of code like in the following example.
```python
from idealarm import ideAlarm, ARMINGMODE, ZONESTATUS
```
Just insert the code at the beginning of your jython script. The above example will give you access to the `ideAlarm` object and to the `ARMINGMODE` and `ZONESTATUS` constants (python dictionaries).

## The ideAlarm object
The ideAlarm object is the top level parent object of ideAlarm. It provides functions to query and manipulate your ideAlarm system.

* ### ideAlarm.isArmed(zone='1'):
	+ Returns `True` if the zone given is armed.
	+ **Parameter**
	+ 	+ zone: (integer or string) The zone's name or ordinal number. Defaults to the zone first defined in the configuration file.
	+ **Return value**
	+ 	+ (boolean)
	+ **Usage example**
	+ 	+ `if ideAlarm.isArmed('My Home'):`



## alarm object constants
alarm.**ZS_NORMAL**, alarm.**ZS_ALERT**, alarm.**ZS_ERROR** alarm.**ZS_TRIPPED**, alarm.**ZS_TIMED_OUT** : Possible alarm zone statuses.

alarm.**SENSOR_CLASS_A**, alarm.**SENSOR_CLASS_B** : Sensor classes.

## The zone object
To work with a zone object, you'll need to retrieve it first. Use the alarm object to [retrieve one of your zones](#alarmzonesz). If you need to access it repeatedly you can save the zone object in a local variable like this: `local myZone = alarm.zones('Laundry Room')`. Then you can call a function like this: `myZone.disArmZone(domoticz)`. However if you only need to make a single call to a function you might as well skip storing the zone object in a variable and just do something similar to: `alarm.zones('Laundry Room').disArmZone(domoticz)` Below are the attributes and functions that you can use for the ideAlarm zone object.

* ### zone.alertDevices
	+ table. The alert devices collection. The Domoticz device names of the devices that shall make you aware about an alert.
* ### zone.armAwayToggleBtn
	+ string. The Domoticz virtual switch device name of the device that toggles the zone between "Disarmed" and "Armed Away".
* ### zone.armingMode(domoticz)
	+ Retrieves the zone's arming mode.
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ **Return value**
	+ 	+ (string) The arming mode. It will be one of domoticz.**SECURITY_DISARMED**, domoticz.**SECURITY_ARMEDHOME** or domoticz.**SECURITY_ARMEDAWAY**
	+ **Usage example**
	+ 	+ `if (alarm.zones('My Home').armingMode(domoticz) == domoticz.SECURITY_DISARMED) then print('Heureka!') end`

* ### zone.armHomeToggleBtn
	+ string. The Domoticz virtual switch device name of the device that toggles the zone between "Disarmed" and "Armed Home".
* ### zone.armingModeTextDevID
	+ integer. The Domoticz virtual text device idx of the device that displays the zone's arming mode.
* ### zone.armZone(domoticz, armingMode, delay)
	+ Use this function to arm a zone
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ 	+ armingMode (string) The arming mode that the zone shall be set to. It must be one of domoticz.**SECURITY_ARMEDHOME** or domoticz.**SECURITY_ARMEDAWAY**
	+ 	+ delay: (integer)  _Optional_. Number of seconds to wait before the new arming mode will be set.
	+ **Return value**
	+ 	+ (nil)
	+ **Usage example**
	+ 	+ `alarm.zones('My Home').armZone(domoticz, domoticz.SECURITY_ARMEDAWAY, 20)`
* ### zone.canArmWithTrippedSensors
	+ boolean. Determines whether this zone allows arming even though there are tripped sensors at the moment of arming. Individual sensors can be excluded from this requirement by setting the sensor configuration value armWarn to false.
* ### zone.disarmZone(domoticz)
	+ Use this function to disarm a zone
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ **Return value**
	+ 	+ (nil)
	+ **Usage example**
	+ 	+ `alarm.zones('My Home').disarmZone(domoticz)`
* ### zone.entryDelay
	+ integer. The zone's entry delay in seconds.
* ### zone.exitDelay
	+ integer. The zone's exit delay in seconds.
* ### zone.isArmed(domoticz)
	+ Checks if the whether the zone is armed (in any of the 2 arming modes domoticz.**SECURITY_ARMEDHOME** and domoticz.**SECURITY_ARMEDAWAY**)
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ **Return value**
	+ 	+ (boolean) true if armed. false if disarmed.
	+ **Usage example**
	+ 	+ `if alarm.zones('My Home').isArmed(domoticz) then domoticz.log('Safe and sound',  domoticz.LOG_INFO) end`
* ### zone.isArmedAway(domoticz)
	+ Checks if the whether the zone is armed away (domoticz.**SECURITY_ARMEDAWAY**)
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ **Return value**
	+ 	+ (boolean) true if Armed Away, otherwise false.
	+ **Usage example**
	+ 	+ `if alarm.zones('My Home').isArmedAway(domoticz) then domoticz.log('Safe and sound',  domoticz.LOG_INFO) end`
* ### zone.isArmedHome(domoticz)
	+ Checks if the whether the zone is armed home (domoticz.**SECURITY_ARMEDHOME**)
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ **Return value**
	+ 	+ (boolean) true if Armed Home, otherwise false.
	+ **Usage example**
	+ 	+ `if alarm.zones('My Home').isArmedHome(domoticz) then domoticz.log('Safe and sound',  domoticz.LOG_INFO) end`
* ### zone.mainZone
	+ boolean. Determines whether the zone has been defined as the main zone. (E.g default zone)
* ### zone.name
	+ string. The zone's name.
* ### zone.sensorConfig(sName)
	+ Looks up and returns the sensor configuration object by given sensor name. Generates an error if a sensor can not be found.
	+ **Parameter**
	+ 	+ sName: (string) The name of the sensor that the configuration shall be retrieved for.
	+ **Return value**
	+ 	+ (table) The sensor configuration table.
	+ **Usage example**
	+ 	+ `domoticz.log(alarm.zones('My Home').sensorConfig('My Door').nagTimeoutSecs, domoticz.LOG_INFO)`
* ### zone.sensors
	+ table. The zone's sensors.
* ### zone.status(domoticz)
	+ Retrieves the zone's status.
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ **Return value**
	+ 	+ (string) The alarm zone's status. See [possible statuses](#alarm-object-constants).
* ### zone.statusTextDevID
	+ integer. The Domoticz virtual text device idx of the device that displays the zone's status.
* ### zone.syncWithDomoSec
	+ boolean. Determines whether this zone's status shall synchronize with the Domotic's built in security panel.
* ### zone.toggleArmingMode(domoticz, armingMode)
	+ Use this function to toggle the arming mode between "Disarmed" and the supplied armingMode.
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ 	+ armingMode (string) The arming mode that the zone shall be set to. It must be one of domoticz.**SECURITY_ARMEDHOME** or domoticz.**SECURITY_ARMEDAWAY**
	+ **Return value**
	+ 	+ (nil)
	+ **Usage example**
	+ 	+ `alarm.zones('My Home').toggleArmingMode(domoticz, domoticz.SECURITY_ARMEDAWAY)`
* ### zone.trippedSensors(domoticz, mins, armingMode, isArming)
	+ Use this function to retrieve a list of tripped sensors for the zone. (E.g. sensors with a state of "Open", "On") Sensors that have been configured as disabled won't be included. Also, this function will respect the sensor classes (alarm.SENSOR_CLASS_A and alarm.SENSOR_CLASS_B), that is the sensor is considered tripped in the context of it's class together with the arming mode.
	+ **Parameter**
	+ 	+ domoticz: (table)  The domoticz object.
	+ 	+ mins: (integer) _Optional_. The number of minutes that a sensor must have changed it's state within to be included in the result. (Useful because a burglar suspect may actually close the door after opening it!) If the mins parameter is set to 0, only the currently tripped sensors will be returned. If omitted it will default to 1 minute.
	+ 	+ armingMode: (string) _Optional_. (Any of the 3 arming modes domoticz.**SECURITY_DISARMED** , domoticz.**SECURITY_ARMEDHOME** and domoticz.**SECURITY_ARMEDAWAY**) A sensor will be considered tripped in the context of an arming mode. If omitted it will default to the zones current arming mode.
	+ 	+ isArming: (boolean) _Optional_. If this variable is set to true this function will ignore sensors that have been configured with armWarn == false. It's typically used in an arming attempt scenario.
	+ **Return value**
	+ 	+ (table) A table with the Domoticz device objects
	+ **Usage example**
	+ 	+ `for _, sensor in ipairs(alarm.zones('My Home').trippedSensors(domoticz, 1, domoticz.SECURITY_ARMEDAWAY, isArming)) do
			msg = msg..sensor.name..' tripped @ '..sensor.lastUpdate.raw..'. '
		end`

## The sensor configuration object
To get the sensor configuration object for a zone, you'll need to retrieve it . Use the zone objects function [sensorConfig(sName)](#zonesensorconfigsname) to retrieve one of your sensor configuration object. 

If you need to access it repeatedly you can save the sensor configuration object in a local variable like this: `local sensorConfig = alarm.zones('My Home').sensorConfig('My Door')`. Then you can access the configuration like  this: `sensorConfig.nagTimeoutSecs`. However if you only need to get a single configuration value you might as well skip storing the sensor configuration object in a variable and just do something similar to: `alarm.zones('My Home').sensorConfig('My Door').nagTimeoutSecs` Below are the attributes that you can use for the ideAlarm sensor configuration object.

* ### sensorConfig.armWarn
	+ boolean. Determines if the sensor shall be included in the tripped sensors warning while attempting to arm. If set to false, the sensor will also bypass the requirement that all sensors must be untripped before arming a zone when the zone option [canArmWithTrippedSensors is disabled](#zonecanarmwithtrippedsensors)
* ### sensorConfig.class
	+ string. The sensors class. It shall be one of alarm.SENSOR_CLASS_A and alarm.SENSOR_CLASS_B.
* ### sensorConfig.enabled
	+ boolean. If set to false, ideAlarm will ignore this sensor completely.
* ### sensorConfig.nag
	+ boolean. Reserved for future functionality.
* ### sensorConfig.nagTimeoutSecs
	+ integer.  Reserved for future functionality.