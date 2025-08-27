## Functionality
## **Actions based on condition**
* Doesn't work for simulated units since there is no simulated service units 
* Intelock supports BACnet in both condition and action
<img width="1621" height="859" alt="image" src="https://github.com/user-attachments/assets/1314d38d-10b8-4aa3-97f7-5c7e735b0a28" />
* Interlock supports WRC in both conditions and action 
<img width="1621" height="853" alt="image" src="https://github.com/user-attachments/assets/ba6bace3-225d-456a-9d30-6d1bba51da8f" />


### NG interlock notes:
* Doesn’t work for line 2 simulated units since we don’t have service units there so need to be tested on different lines (known issue)
* Cloud interlock uses istat data even for control unit conditions, so if we don't have pro data, nothing works.
* in NG we have special flag to emulate istats, but it's disabled by default and needs to be enabled for rule to work
* Only interlocks on the same NG device will trigger
