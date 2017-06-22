If you use Wavebox on more than one computer it can be helpful to have your accounts synced. We're busy working on an auto-sync feature for Wavebox that will allow you to sign in on a second machine and have your accounts auto-populated but until this here's a quick way to copy your configuration from one machine to another.

Starting in version 3.1.9 we added a handy Import and Export tool to Wavebox, making this process much easier.

## Version 3.1.9 and above

These steps will guide you through the process of copying your accounts from one machine to another. Note that any accounts or configuration you already have setup on the second machine **will be overwritten**

1.) On the computer you want to copy the accounts from, open your Wavebox Preferences by clicking on the settings cog, or going to the Main menu and selecting Preferences

![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_import_export_1.png)

2.) Find and click the `Export` button. This will ask you where you want to save your exported accounts
![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_import_export_2.png)

3.) On the computer you're copying the accounts to, open your Wavebox Preferences as in step 1, then click the `Import` button. This will ask you to locate the data file and will then import your accounts & settings.
![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_import_export_3.png)

4.) Once your accounts have been imported you may need to sign back into some of the services so you and Wavebox have access to them
![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_import_export_4.png)

That's it! You should be all setup now on your second machine!

## Version 3.1.8 & below

The first thing to do is find out where the configuration files are stored on your machine. Depending on the Operating System you use, will depend on where your configuration files are stored...

* **macOS** `~/Library/Application Support/wavebox/` e.g. `/Users/john/Library/Application Support/wavebox/`
* **Windows** `C:\Users\<User>\AppData\Roaming\wavebox\wavebox\` e.g. `C:\Users\John Doe\AppData\Roaming\wavebox\wavebox\`
* **Linux**
  * **Installed via Snap (64-bit)** `~/snap/wavebox/current/.local/share/wavebox` e.g. ` /home/john/snap/wavebox/current/.local/share/wavebox`
  * **Installed via Snap (32-bit)** `~/snap/wavebox-ia32/current/.local/share/wavebox` e.g. ` /home/john/snap/wavebox-ia32/current/.local/share/wavebox`
  * **Other Install methods** `~/.local/share/wavebox/` e.g. `/home/john/.local/share/wavebox/`

Once you've found the `wavebox` configuration folder you need to find four files. (Depending on how you've configured Wavebox, some of these files may not be present. Don't worry, just copy the ones that are). The files to find are...

* `app_db.json`
* `avatar_db.json`
* `mailboxes_db.json`
* `settings_db.json`

Once you've found these files, make sure Wavebox is closed on both machines and then copy them from one machine to another. Launch Wavebox on the second machine and if it's worked correctly you should see all your accounts in the sidebar. It's important to note that you will have to go through each account in turn and sign back in at this time.