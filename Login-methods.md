# 🍪 Cookies

![image](https://user-images.githubusercontent.com/5990550/210383247-5575d503-9d28-46ba-b586-7f8085b9311b.png)

The current login process of Idle Master Extended is to extract the cookie data you have on the Steam webpage and paste it into Idle Master Extended. Cookie information can be extracted from your browser.

1. Login to the official Steam website in your default web browser

1. Find your Steam cookie data in your web browser
    
   - **Alternative 1**: Use a cookie editor ([Edge](https://microsoftedge.microsoft.com/addons/detail/cookieeditor/neaplmfkghagebokkhpjpoebhdledlfi)) ([Chrome](https://chrome.google.com/webstore/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm)) ([Firefox](https://addons.mozilla.org/en-US/firefox/addon/cookie-editor/))
    
    - **Alternative 2**: Without any browser addon: Press `F12` > `Application` / `Storage` > `Cookies` > Select the Steam website
      - ![image](https://user-images.githubusercontent.com/5990550/96625830-fa047c80-130e-11eb-813b-e0c62bec4393.png)

1. Open the Idle Master Extended Authentication Window to insert your cookie credentials:
    - **Alternative 1**: Press `Log in` in Idle Master Extended ([version v1.8.0 and above](https://github.com/JonasNilson/idle_master_extended/releases/tag/v1.8.0))
    - **Alternative 2**: Open the settings window (`File` > `Settings`) in Idle Master Extended and click on the lock symbol to display the authentication data fields 
      - ![image](https://user-images.githubusercontent.com/5990550/96626283-94fd5680-130f-11eb-9882-8146bcf6751a.png)

1. Copy and paste the cookie data from your browser into the fields and press `Update`:
    - `sessionid`
    - `steamLoginSecure` (NOTE: Never share this cookie with anyone. Never! It is more valuable than your password.)
    - `steamParental`/`steamMachineAuth` (not required for all accounts, read more below under **Troubleshooting**)

1. Verify that the login was accepted. If not, try the troubleshooting steps described below.


## Troubleshooting Cookies

In some situations the `sessionid` and `steamLoginSecure` might not be enough to verify your Steam login and you will get the following message:
  - ![image](https://user-images.githubusercontent.com/5990550/187064226-cd399b79-020c-497c-bf01-58b1f055f4d2.png)

One of the following will likey help you successfully login with Idle Master Extended:

1. Do you have [Family View / parental controls enabled on the Steam account?](https://store.steampowered.com/parental/set)
    - Fill in the `steamParental` cookie field.

1. Do you have a cookie `steamMachineAuth` in your browser cookies?
    - Fill that one into the `steamParental` cookie field ([more info here](https://github.com/JonasNilson/idle_master_extended/issues/314#issuecomment-1179745276))
      - ![image](https://user-images.githubusercontent.com/5990550/96625455-82cee880-130e-11eb-9c10-3ef99d8409f6.png)


---

# Credentials (not available)
⚠ Steam no longer allows IE based browsers to log in: https://github.com/JonasNilson/idle_master_extended/issues/307 ⚠

Enter your Steam credentials, and potentially your Steam Guard code (if you have protected your account)

* ![image](https://user-images.githubusercontent.com/5990550/98472474-9bd30700-21f3-11eb-9062-e9e0645596cb.png)

* ![image](https://user-images.githubusercontent.com/5990550/96624690-5d8daa80-130d-11eb-8b76-0830501886fb.png)


# Quick-Login (not available)
⚠ This feature has been disabled on the website and is therefore obsolete ⚠

A more thorough description is available here: [Quick-login](Quick-login)