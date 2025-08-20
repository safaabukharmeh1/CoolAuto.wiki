# General Details

* Only works while the unit is On (i.e. we do not turn on the unit, ever)
* Works immediately after rule is set (set point updated) 
* if the unit is off and turned on while the rule is already set it may take up to 5 min to run ! 

* DS is not available in control unit settings/unless
    * unit is set to DS from prof then you can control it or 
    * a device with DS flag is enabled is registered to the site then site will have DS always enabled for that site in control.

---
Example (default values):

* > when heat 18  |  cool 28 
* > Cool → room temp >= 24 set setpoint to 28, mode to cool 
* > Heat → room temp <= 22 set setpoint to 18, mode to heat

*Note to be confirmed: when temp is 23 setpoint is changed but not mode