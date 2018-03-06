# Glossary of ideAlarm Terminology
All definitions are explained in the context of being used in [ideAlarm](#idealarm)

- [A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [Q](#q) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [X](#x) [Y](#y) [Z](#z)

## A
### Alarm
Alarm (E.g. alarm system) is a system that gives an audible, visual or other form of alarm signal about a problem or condition.
### Alarm State
Alarm State is the state of a [zone](#zone). It can be one of "Normal", "Arming", "[Alert](#alert)", "Error", "Tripped" or "Timed Out".
### Alert
Alert is an [alarm state](#alarm-state) that typically causes the [sirens](#siren) (if any) to sound.
### Arming
"Arming" is the action of putting a [zone](#zone) into a an [arming mode](#arming-mode) of "[Armed Away](#armed-away)" or "[Armed Home](#armed-home)". The delay before the zone enters the new arming mode is called [exit delay](#exit-delay).
### Arming Mode
The arming mode state tells the alarm system how react when a [sensor](#sensor) in a [zone](#zone) is detecting an open door for example. There are three possible arming modes. If the arming mode is "[Disarmed](#disarmed)" nothing will happen. However if the arming mode is set to "[Armed Away](#armed-away)" or "[Armed Home](#armed-home)" then (depending on the [sensor class](#sensor-class)) the sensor will be considered as [tripped](#tripped) and might trigger an [alarm state](#alarm-state) change.
### Armed Away
"Armed Away" is an [arming mode](#arming-mode) state that is typically used when there is no one at home.
### Armed Home
"Armed Home" is an [arming mode](#arming-mode) state that is typically used when there is someone at home, possibly sleeping.
## B
## C
## D
### Disarmed
"Disarmed" is an [arming mode](#arming-mode) state that is typically used to prevent any alerts to occur even if sensors might for example be indicating that a door is open.
### Disarming
"Disarming" is the action to change an armed zone into a [disarmed](#disarmed).
## E
### Entry delay
The time delay in seconds before an [alert](#alert) occurs after a [sensor](#sensor) has been [tripped](#tripped).
### Error
Error is an [alarm state](#alarm-state) that informs that an error has occurred in the alarm [zone](#zone).
### Exit delay
The time delay in seconds between the point of [arming](#arming) and the point when the new [arming mode](#arming-mode) becomes active. During the delay, triggering a sensor (opening a door or moving in front of a motion sensor, etc.) will not cause an [alert](#alert).
## F
## G
## H
## I
### ideAlarm
ideAlarm is the name of this [alarm](#alarm) system. It was formed putting the two words _ideal_ and _alarm_ together.
## J
## K
## L
## M
## N
### Nagging
IdeAlarm can be set up to harass you constantly to close doors and windows that you have forgotten to lock/close.
## O
### openHAB
A vendor and technology agnostic open source automation software for your home. For more information visit: [The openHAB Home Page](https://www.openhab.org/)
## P
## Q
## R
## S
### Section
A section is one or more electronic devices (sensors) whose purpose is to detect events or changes in its environment and send the information to openHAB. (Previously used term was sensor)
### Sensor class
Each [sensor](#sensor) is associated with one of two sensor classes (SENSOR_CLASS_A or SENSOR_CLASS_B).
SENSOR_CLASS_A, sensor can be [tripped](#tripped) in both [arming modes](#arming-mode). E.g. "Armed Home" and "Armed Away".
SENSOR_CLASS_B, sensor can be tripped in arming mode "Armed Away" only.
### Siren
A siren is a loud noise making device.
## T
### Timed Out
"Timed Out" is an [alarm state](#alarm-state) that will happen if an [entry delay](#entry-delay) has passed without [disarming](#disarm) the [zone](#zone).
### Trigger
Trigger or triggering is the... **CONTENT NEEDED**
### Tripped
Tripped is a [sensor](#sensor) logical state in the context of an [arming mode](#arming-mode). When a sensor is tripped, it will [trigger](#trigger) an [alarm state](#alarm-state) change. For example, a sensor that has detected an open door. For a sensor to be considered as tripped, it must first have detected the change (E.g. a door is open, smoke is detected etc..) and then the tripped condition will be evaluated in the context of the  [alarm](#alarm)s current arming mode and the sensors [sensor class](#sensor-class). A sensor will never be considered to be tripped if the zone is [disarmed](#disarmed).
### Tripping
Tripping is the action to ... TODO: Is there a confusion between tripping and triggering?
## U
## V
## X
## Y
## Z
### Zone
[Sensors](#sensor) are connected to ideAlarm grouped together as a Zone (sometimes referred to as alarm zone) for the purpose of better identifying and controlling [alarm](#alarm) conditions. A zone can be restricted to a specific geographical area like your entire home or a garden shed but you can also put a certain kind of [sensors](#sensor) like smoke detectors in a zone. Each zone can be individually armed and configured.