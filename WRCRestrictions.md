### WRC provides a set of restrictions that can be applied to control units (HVAC level/Thermostat). 

These restrictions are applied either:

* Manually: Restrictions are enforced immediately when configured (HVAC changes/Via thermostat, so when changed from the CoolAutomation apps it looks like it was changed and then change gets reversed within around a minute).

   Note: LocalUnits/LocalControl app, wrc locks work only for hvac changes NOT from EDGE(local and cloud), and so for testing we use the terminal in the     console app and send direct commands like on/off, SP etc.

* By Schedule: Restrictions are enforced according to predefined time periods using the available scheduler.
<img width="913" height="878" alt="image" src="https://github.com/user-attachments/assets/ba3c33a1-a21f-4158-abac-2c5ea3d08095" />


## Key features includes:

* Restriction Scheduling: Define specific time ranges during which restrictions are active, with schedule End Options 
1.    Return to previous settings
1.    Allow all
1.    Keep schedule settings

* Copy Settings: Copy unit settings (excluding schedules) from one unit to other unit/s units for quicker configuration.

Known Issues: 
https://coolautomation.atlassian.net/browse/CS-351