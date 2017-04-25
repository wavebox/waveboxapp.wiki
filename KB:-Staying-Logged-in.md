Wavebox logs into your accounts in a similar way to how your web browser works. This means that periodically you'll need to sign back into them for security reasons. In most instances you should stay signed in for 30 days or so without any extra configuration, however for some accounts and in some environments you may need to perform some extra steps to ensure that you stay logged in.

## Microsoft Accounts
When signing into your Microsoft Account (Office365 or Outlook) you need to remember to check the `Keep me Signed in` checkbox

![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_staying_signedin_microsoft.png)

## Accounts using Single Sign on (SSO)
If you find that you're repeatedly and reliably signed out every time that you launch Wavebox this may be because your authentication provider is using Single Sign on in a way that Wavebox can't automatically configure itself with. In these instances you can force Wavebox to remember the authentication Cookies for 30 days after sign in. Here's how to do this...

1. Right click on your account and go to `Account Settings`.![](https://raw.githubusercontent.com/wavebox/waveboxapp/master/.github/kb_staying_signedin_sso1.png)

2. Toggle the option to `Artificially Persist Cookies` so it's now enabled.![](https://raw.githubusercontent.com/wavebox/waveboxapp/master/.github/kb_staying_signedin_sso2.png)

3. Restart Wavebox & sign back into your account. This account should now stay signed in.
4. You may find that after 30 days or so your account doesn't sign out correctly and your auth provider will display a message that your credentials are incorrect. To sign back in, right click on the affected account and pick `Re-Authenticate`. This will clear your cookies and allow you sign back in.![](https://raw.githubusercontent.com/wavebox/waveboxapp/master/.github/kb_staying_signedin_sso3.png)


