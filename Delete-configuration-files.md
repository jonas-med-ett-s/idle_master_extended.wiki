Some issues can be traced back to the configuration files stored on your local computer. To get a hard reset of the application those configuration files need to be deleted.


## Find and delete the configuration files

NOTE: The configuration files can be found under `%USERPROFILE%\AppData\Local\IdleMasterExtended\` (you can copy-paste that into Windows Explorer) if you want to browse to them manually.

1. Open Idle Master Extended (v1.8.0 or later)

1. Go to `File > Settings` and press `Browse Local ApplicationData`. This will open the directory for you.
    - The configuration files can be found under `%USERPROFILE%\AppData\Local\IdleMasterExtended\` if you want to browse to them manually.

1. Select the folders you want to delete and press `Delete`
    - ![image](https://user-images.githubusercontent.com/5990550/96371860-33e54f80-1164-11eb-9300-1d780872b349.png)

1. Restart Idle Master Extended
  
By deleting all the directories under `%USERPROFILE%\AppData\Local\IdleMasterExtended\` there won't be any configurations left and Idle Master Extended will create new configuration files on startup.