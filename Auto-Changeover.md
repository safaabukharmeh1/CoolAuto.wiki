### Auto changeover changes the site/unit mode based on temp threshold vs room temp

## General notes
* Auto changeover is available for control if selected site has a device with `isEnableChangeover=true`
* There is an issue in Daikin that all units of the same system needs to be in the same mode
* System can belong to 1 rule /  rule can have more than 1 system
* It applies the condition if current unit mode is cool or heat and status is on only (there is a request to apply regardless unit statusregardless unit status)
* First change takes shorter than second, second may take longer 



### Example:
**roomtemp** vs **setpoint**

* if sp > rt by the set threshold  -> Change Mode to Heat
* if sp < rt by the set threshold  -> Change Mode to Cool

Professional App
> <img width="313" height="980" alt="image" src="https://github.com/user-attachments/assets/94a59416-aa4a-493d-92ef-2dfb522cd6d3" />
> <img width="1932" height="940" alt="image" src="https://github.com/user-attachments/assets/0c53b86b-45e4-455e-a562-ae17fe845b28" />
> <img width="1907" height="926" alt="image" src="https://github.com/user-attachments/assets/f0b28efb-7ea1-4720-bb3b-6bf6e9674401" />


Control App
> <img width="411" height="925" alt="image" src="https://github.com/user-attachments/assets/395752a0-dc4d-40ee-9613-bea0a031ba25" />
> <img width="406" height="651" alt="image" src="https://github.com/user-attachments/assets/f9a8360f-054c-4936-a60f-c435d8350eab" />
> <img width="386" height="871" alt="image" src="https://github.com/user-attachments/assets/9c4d1ad4-f4db-46fa-aa39-99eb8cfdcf2e" />
