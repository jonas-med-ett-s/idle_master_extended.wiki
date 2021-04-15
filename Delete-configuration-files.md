Some issues can be traced back to the configuration files stored on your local computer. To get a hard reset of the application those configuration files need to be deleted.

The configuration files can be found under `%USERPROFILE%\AppData\Local\IdleMasterExtended\`
  * ![image](https://user-images.githubusercontent.com/5990550/96371860-33e54f80-1164-11eb-9300-1d780872b349.png)

By deleting all the directories under `%USERPROFILE%\AppData\Local\IdleMasterExtended\` there wont be any configurations left and Idle Master Extended will create new configuration files on startup.