Known Issues: 
https://coolautomation.atlassian.net/browse/CS-351  
### WRC provides a set of restrictions that can be applied to control units (HVAC level/Thermostat). 


These restrictions are applied either:

* Manually: Restrictions are enforced immediately when configured, so when changed from the CoolAutomation apps it will look like it was changed but then after a while changes on restricted controls gets reversed within around a minute).

   *Note: For edge devices behavior is slightly different, WRC locks works only on HVAC/thermostat level to prevent "foreign" changes, and it is not applied when changes are done from local/cloud apps.
For testing direct commands through console/config apps can be used.


* By Schedule: Restrictions are enforced according to predefined time periods using the available scheduler.
<img width="913" height="878" alt="image" src="https://github.com/user-attachments/assets/ba3c33a1-a21f-4158-abac-2c5ea3d08095" />


## Key features includes:

* Restriction Scheduling: Define specific time ranges during which restrictions are active, with schedule End Options 
1.    Return to previous settings
1.    Allow all
1.    Keep schedule settings

* Copy Settings: Copy unit settings (excluding schedules) from one unit to other unit/s for faster configuration.

Known Issues: 
https://coolautomation.atlassian.net/browse/CS-351

## How to test WRC Locks on Edge devices:
When restricting state, mode or setpoint from the LocalControl App, commands needs to be sent from the local config app terminal, like `off L1.001` or `SP L1.001 23` or `cool L1.001` or `heat L1.001`, and verify using the `ls` command that locks are applied and state/mode/or setpoint has not changed 