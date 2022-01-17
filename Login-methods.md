If one login method fails for some reason there are ways to get around them. Currently there are three ways to login using Idle Master Extended: Quick-login, entering credentials (username and password) and by entering your Steam cookies.

# Credentials
Enter your Steam credentials, and potentially your Steam Guard code (if you have protected your account)

* ![image](https://user-images.githubusercontent.com/5990550/98472474-9bd30700-21f3-11eb-9062-e9e0645596cb.png)

* ![image](https://user-images.githubusercontent.com/5990550/96624690-5d8daa80-130d-11eb-8b76-0830501886fb.png)

# Cookies
One quick way to make it work without going through the login process is to extract the cookie data you have on the Steam webpage and paste it into Idle Master.

Enter your Steam cookie data under . Cookie information can be extracted from your browser: https://github.com/JonasNilson/idle_master_extended/issues/27#issuecomment-577597720

1. Login to the official Steam website
1. Find your cookie data (Press `F12` > `Application` > `Cookies` > Select the Steam website)
    * ![image](https://user-images.githubusercontent.com/5990550/96625830-fa047c80-130e-11eb-813b-e0c62bec4393.png)
1. Open the settings window (`File` > `Settings`) in Idle Master Extended and click on the lock symbol to display the authentication data fields 
    * ![image](https://user-images.githubusercontent.com/5990550/96626283-94fd5680-130f-11eb-9882-8146bcf6751a.png)
    * ![image](https://user-images.githubusercontent.com/5990550/96625455-82cee880-130e-11eb-9c10-3ef99d8409f6.png)
1. Copy and paste the cookie data from your browser into the fields:
    * `sessionid`
    * `steamLoginSecure`
    * (`steamParental` is typically **not** required)

# Quick-Login
⚠ This feature has been disabled on the Steam login page and is therefore obsolete and will be removed in a future release ⚠

## Dependency
Idle Master Extended previously depended on a Javascript function on the Steam login page, `LoginUsingSteamClient`, to perform the "quick login" function - which has recently been removed.

```
webBrowserAuthentication.Document.InvokeScript("LoginUsingSteamClient", new object[] { "https://steamcommunity.com/" });
```

The current Steam login page Javascript: https://steamcommunity.com/public/shared/javascript/shared_global.js

A cached version of the Javascript function is available here: https://github.com/SteamDB2/Steam-Client/blob/7662b957d1e6a686f98575174df7a29adeadbc64/steamcommunity.com/public/shared/javascript/shared_global.js#L4271

## (Legacy) Description
Log in by the click of a button without entering any credentials (requires Steam to be running).

* ![image](https://user-images.githubusercontent.com/5990550/98472437-662e1e00-21f3-11eb-8fc0-d14a46f89b37.png)

A more thorough description is available here: [Quick-login](Quick-login)