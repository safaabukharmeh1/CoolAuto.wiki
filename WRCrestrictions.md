WRC locks are on hardware level, so to test functionality it should be using device terminal through direct command. which was done for NG (local control) through NG config app. but never for a CoolMaster device.

**Testing:**

Schedule and copy settings to can be tested based on toggles status 

**WRC copy validation:** A new feature was added recently to WRC locks, were an alert will be sent if units status hasn't changed according to expected after copying settings, checks happens after 2 minutes once API is done, and a second verification takes place after 2 min.  
So for testing we copy settings along with a schedule to change them within 2 min, and so the second check fails and alert should be sent 
<img width="1611" height="769" alt="image" src="https://github.com/user-attachments/assets/51829b59-02c7-4223-a30a-870b2c5b9d42" />
