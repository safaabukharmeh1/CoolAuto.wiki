### Auto changeover changes the site/unit mode based on temp threshold vs room temp

## General notes
* Auto changeover is available for control if selected site has a device with `isEnableChangeover=true`
* There is an issue in Daikin that all units of the same system needs to be in the same mode
* System can belong to 1 rule /  rule can have more than 1 system
* It only applies the condition if current unit mode is cool or heat and unit is on
* First change takes shorter than second, second may take longer 



### Example:
**roomtemp** vs **setpoint**

* if sp > rt by the set threshold  -> Change Mode to Heat
* if sp < rt by the set threshold  -> Change Mode to Cool
