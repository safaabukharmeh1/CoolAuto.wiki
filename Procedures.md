## Functionality

**When triggered manually, Steps are applied to the specified units.**


### Execution Options:
**1. Run all steps for selected unit(s)**
* Units are chosen at execution time.
* All steps are executed on the same selected unit(s).

**2. Run specific unit(s) per step**
* Units are predefined within the rule itself.
* Each step can run on a different unit or set of units.

### There are three types of steps available in execution rules:
1. **Action**, Performs a defined operation on one or more unit/s, using a specific set of values.

1. **Wait**, Introduces a delay between steps. The wait time must be specified in minutes.

1. **Condition Check**, Functions as an if statement.
* If the check fails, execution can either stop, or
* Continue, in which case the check result will still be recorded in the report.

### Report:
Report is available under "Test Procedure & Logs" with report status and download/rerun options.
in the report you can see all actions with results status and date/time

<img width="1610" height="337" alt="image" src="https://github.com/user-attachments/assets/a1a72061-4cce-43cc-b395-5dbcb13b439a" />


