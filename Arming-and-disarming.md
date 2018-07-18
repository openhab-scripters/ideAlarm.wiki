There are a few ways that you can arm and disarm an ideAlarm zone

## Using the openHAB web GUI
You can of course use the openHAB web GUI to switch the arming mode. This is not very convenient though and is probably useful only for testing.

## Programatically (E.g. using scripts)
You can make scrips in any of openHAB's scripting environments. Below is two jsr223 Jython script examples. Both of them are based on [Jython scripting for openHAB 2.x](https://github.com/steve-bate/openhab2-jython).

### A simple jsr223 Jython script example:

```python
from openhab.rules import rule, addRule
from openhab.triggers import ItemStateChangeTrigger

@rule
class bedRoomArming(object):
    def getEventTriggers(self):
        return [ItemStateChangeTrigger('Bedroom_Switch'), 'ON']
    def execute(self, modules, inputs):
        self.log.info('Bedroom button pushed')
        events.sendCommand('Toggle_Z1_Armed_Home', 'ON')
addRule(bedRoomArming())
```

### A little bit more advanced jsr223 jython script:

If you have a physical button device that you want to push 3 times within 10 seconds to toggle the arming mode. You may want to do like this to make things more obscure, for example if you just use a lighting switch beside the entrance door for arming and disarming. [Security through obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity) In the example below, that physical button item is named 'Spider_Pig_Button'. It's also using the `getItemValue` function from [mylib](https://github.com/OH-Jython-Scripters/mylib).

```python
from openhab.rules import rule, addRule
from openhab.triggers import ItemStateChangeTrigger

from mylib.utils import getItemValue

@rule
class spiderPig(object):
    """
    Keeps track of how many times the Spider Pig Button has been pressed
    Counter will be reset by the expire binding.
    """
    def getEventTriggers(self):
        return [ItemStateChangeTrigger('Spider_Pig_Button', 'ON')]

    def execute(self, modules, inputs):
        qty = getItemValue('Count_Spider_Pig', 0)
        self.log.info('Spider pig was pressed. Qty='+str(qty+1))
        if qty == 2:
            events.sendCommand('Toggle_Z1_Armed_Away', 'ON')
        events.postUpdate('Count_Spider_Pig', str(qty+1))

addRule(spiderPig())
```

Here is what the 2 items look like:

```python
Number Count_Spider_Pig  {expire="10s,command=0"}
Switch Spider_Pig_Button "Spider pig button" <switch> {channel="zwave:device:XXXXXXX:nodeNN:sensor_binary1"}
```

## MQTT Alarm Control Panel
**(Untested)** You can easily integrate an Alarm Control Panel that communicates using MQTT. For example the [MQTT Alarm Control Panel for Home Assistant project](https://www.hackster.io/thanksmister/mqtt-alarm-control-panel-for-home-assistant-a206cc) might work well for integration with ideAlarm.

PREREQUISITS:
* You'd need to set up a MQTT server. Unless you already have one you'd probably want to set up a MQTT message broker such as [Mosquitto](http://mosquitto.org/) on the same server as the one that runs openHAB.
* openHAB [MQTT Binding](https://www.openhab.org/addons/bindings/mqtt1/) should be installed and configured.
* Add two openHAB items like in the example below:
  ```
  String Alarm_CPanel_State   "Alarm CPanel state [%s]" {mqtt=">[mybroker:home/alarm/set:command:*:default]"}
  String Alarm_CPanel_Command "Alarm CPanel command [%s]" {mqtt="<[mybroker:home/alarm/set:command:default]"}
  ```

  In the example above, mybroker is the broker alias as it was defined in the openHAB configuration.

The Alarm Control Panel will send an update to the `Alarm_CPanel_Command` item with a payload to notify ideAlarm to arm or disarm. The MQTT service will use the `Alarm_CPanel_State` item with the payload to notify the Alarm Control Panel of the current ideAlarm state, which will update the interface accordingly.

When the prerequisites are met, it's time to make a [Custom Helper Function](https://github.com/OH-Jython-Scripters/ideAlarm/wiki/Event-Helpers) that will synchronize your newly created items `Alarm_CPanel_State` and `Alarm_CPanel_State` with an ideAlarm zone. There is a [template custom script](https://github.com/OH-Jython-Scripters/ideAlarm/blob/master/automation/lib/python/idealarm/custom_template.py) that we will use as a starter. Note that this is a "lib script" so you'd have to reload the [Jython rule binding](https://github.com/OH-Jython-Scripters/lucid#loading-and-reloading-the-jython-rule-binding) before any changes that you make to the file gets effective.

Change the function onArmingModeChange so that it updates the `Alarm_CPanel_State` item when there is a change of arming mode for a zone. Below is an example:
```python
def onArmingModeChange(zone, newArmingMode, oldArmingMode):
    '''
    This function will be called when there is a change of arming mode for a zone.
    oldArmingMode is None when initializing.
    '''
    if zone.zoneNumber == 1:
        if oldArmingMode is not None:
            pass

        if newArmingMode == ARMINGMODE['DISARMED']:
            events.sendCommand('Alarm_CPanel_State', 'disarmed')
        elif newArmingMode == ARMINGMODE['ARMED_HOME']:
            events.sendCommand('Alarm_CPanel_State', 'armed_home')
        elif newArmingMode == ARMINGMODE['ARMED_AWAY']:
            events.sendCommand('Alarm_CPanel_State', 'armed_away')

    log.debug('Custom function: onArmingModeChange: '+zone.name.decode('utf-8')+' ---> '+kw(ARMINGMODE, newArmingMode))

```

For syncing the new arming modes that comes from the Alarm Control Panel we create a regular jython script. Below is an example of that:

```python
from lucid.rules import rule, addRule
from lucid.triggers import ItemStateChangeTrigger
from logging import DEBUG, INFO, WARNING, ERROR
from idealarm import ideAlarm, ARMINGMODE

@rule
class SyncACPCommands(object):
    def getEventTriggers(self):
        return [ItemStateChangeTrigger('Alarm_CPanel_Command')]

    def execute(self, modules, inputs):
        self.log.setLevel(DEBUG)
        event = getEvent(inputs)
        self.log.debug('Triggering item name: \'' + unicode(event.itemName) + '\', state: ' + str(event.state))

        if event.state == 'ARM_HOME' and ideAlarm.getZoneStatus('MY_ZONE_NAME') != ARMINGMODE['ARMED_HOME']:
            ideAlarm.alarmZones[ideAlarm.getZoneIndex('MY_ZONE_NAME')].setArmingMode(ARMINGMODE['ARMED_HOME'])
        elif event.state == 'ARM_AWAY' and ideAlarm.getZoneStatus('MY_ZONE_NAME') != ARMINGMODE['ARMED_AWAY']:
            ideAlarm.alarmZones[ideAlarm.getZoneIndex('MY_ZONE_NAME')].setArmingMode(ARMINGMODE['ARMED_AWAY'])
        elif event.state == 'DISARM' and ideAlarm.getZoneStatus('MY_ZONE_NAME') != ARMINGMODE['DISARMED']:
            ideAlarm.alarmZones[ideAlarm.getZoneIndex('MY_ZONE_NAME')].setArmingMode(ARMINGMODE['DISARMED'])

addRule(SyncACPCommands())
```
