## Problem description
Idle Master Extended displays the message `Steam is not running` but you have Steam running just fine on your computer.

This is likely caused by having Steam or Idle Master Extended running as an administrator with different process privileges.


## Solution: Run everything as a user

If you are running `Steam` or `Idle Master Extended` as an administrator this will revert that (**NOTE**: If this does not help, or you are unsure how to perform the steps there is another solution down below):

1. Go to where you start your `Steam` client or `Idle Master Extended`, e.g. Desktop or Start menu or the installation directory
1. Right click the application and select `Properties`
1. Go to the tab `Compatibility` and untick `Run this program as an administrator`
    * ![image](https://user-images.githubusercontent.com/5990550/149736765-68fe18f3-cd30-4ba0-a3fd-ffa78e4a3902.png)
1. Restart `Steam` or `Idle Master Extended`
1. Now you should see a valid Steam status in your Idle Master Extended application

Alternative source: [Steam Support: How do I disable Compatibility Mode?](https://help.steampowered.com/en/faqs/view/443B-C1B8-0998-C02A)

## Solution: Ignore Steam client status

This will tell Idle Master Extended to ignore the Steam client status:

1. Go to Idle Master Extended settings: `File -> Settings`
1. Check `Ignore Steam client status`
    * ![image](https://user-images.githubusercontent.com/5990550/149736089-3a6f8f02-296d-468c-9043-f3f8f805d2cb.png)
1. Press `Accept`
1. Verify that the status message says something similar to `Steam client status ignored`
    * ![image](https://user-images.githubusercontent.com/5990550/149738240-03b3886a-e655-4bda-bc41-6b2245726e4c.png)
1. Now you are good to go idling your Steam Trading Cards

## Example issues
* https://github.com/JonasNilson/idle_master_extended/issues/265
* https://github.com/JonasNilson/idle_master_extended/issues/209
* https://github.com/JonasNilson/idle_master_extended/issues/191
* https://github.com/JonasNilson/idle_master_extended/issues/45
