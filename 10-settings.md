## AUTOMATIC SWITCHING:
The sonoff can switch automatically based on the time (timers) or based on sensor readings (e.g. thermostate)
via the webinterface we can do all the configuration. For instance we can configure a thermostate, when we connected a temperature sensor<br>
## setup a thermostate
You will get a very advanced thermostate that sends the sensor readings and the state of the relay via mosquitto.
In our domotica software we can see a chart of the temperature and we can see if the thermostate switched off or on.
We can monitor these things on our phone and we can de change the settings easely.

Click : menu-> sensors-> Now we can choose the adequate sensor and save. Next we click "thermostate", here we can set the behaviour of the thermostate, e.g. switch on when the temperature is higher than the set value (or reversed). Save this. Now we go to "menu > settings" and choose the automation we want (thermostate). When this is saved the thermostate starts working, provided that the debug checkbox in "settings" is unchecked (we are not in debug mode).<br>
Visit the info page to get more info, the value of senSor should be 3.

![sensor](https://github.com/user-attachments/assets/39cde721-b7fe-404c-887e-071a68cde89a)

## Setup a hygrostate  
this works in the same way as the thermostate.
## Setup a light-sensitive switch  
this also works in the same way as the thermostate.

## Setting on/off timers
You can set 4 different timers. Enter the switching times and select whether this is an absolute time or relative to sunrise or sunset.
Check on which days the switch should be active. In the 'active automation' selectbox, choose the option 'on/off timers'

## Setup a body sensor
We can set a sensor and its behaviour (does it have to work during the day and/or night, how long does the swith stays on, etc. All the events are send with mosquitto.