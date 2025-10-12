This App is local on the NG device and can only see it's local units 
So for example if we add a setback rule from the professional app that includes units from another device other than The NG device local units, these rules will be deleted by the local control app 
If we register an NG device through the professional app and add rules, schedules to it, these will be synced with local control, and if device was unregistered then all rules/schedules will be deleted 
it is possible to add rules/schedules from the LocalControl app to units before device is being registered through the professional app and they will be synced with the professional app after device registration.

### Local control app features:
* **Control (can Only see device's local units)**
* **User management (No invites)**
* **Unit settings** (To edit unit name, show/hide, Louver control, Fan speed contro, Enabled/Disable autotimer, and enable/disabled temperature limits)
* **Group management** (Add edit/delete units groups)
* **System control** (Do actions on systems like mode and on/off) + other functionalities are disabled for now (add/edit system)
* **Site Management - Disabled 
* **Control Settings**
    1. **Auto changeover**, similar to professional app (with external site temp not implemented yet)
    1. **SetBack** (only for local device units, deletes rules from the professional app that include other device's units)
    1. **WRC Restrictions**, I identical to the professional app
     > to test you need to use the terminal in the local config app. You set wrc locks from the professional app or local app for state, mode or setpoint, then send    
    control commands from terminal, like off L1.001 or SP L1.001 23 or cool L1.001 or heat L1.001 , and check with ls . state, mode or setpoint should be     restored if specified control is locked.
And for the schedule you need to add a schedule 2 minutes earlier and wait to check toggles status changing for both start time and end time.
    1. **App Control**, Identical to professional app 
     > To test Limits you need to Limit specific unit control and verify that it is limited in the unit control screen and that toggles status is being saved. And for the schedule you need to add a schedule 2 minutes earlier and wait to check toggles status changing for both start time and end time.







