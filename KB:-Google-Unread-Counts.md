Gmail and Google Inbox can both be configured to handle messages unread messages in different ways. To make sure that Wavebox reports the correct the unread count and notifications for your account you need to ensure it's configured in the same way as your account. When adding your account for the first time you'll be prompted with different sync options, but if you change how you use your Google account or wasn't sure at the time it's easy to change those later.

# Gmail
Gmail itself has 5 different inbox types. The first thing we need to do is find out which one you're using. You can either do this from within your web-browser or wavebox, whichever you prefer.

1. Open your Gmail account settings
 ![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_google_unread_counts_setup1.png)

2. Select the **Inbox** tab along the top and you'll find the **Inbox type** dropdown with one of the 5 types selected. You'll need to make a note of which one you have selected.
 ![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_google_unread_counts_setup2.png)

3. Open your Wavebox account settings, but right clicking on your account in the left-toolbar and clicking account settings
 ![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_google_unread_counts_setup4.png)

4. Finally find the **Unread Mode** setting under the Gmail heading and use the table below to ensure the inbox type you have selected in Gmail matches the unread mode you have setup in Wavebox

 ![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_google_unread_counts_setup3.png)

 | Gmail Inbox Type        | Wavebox Unread Mode                 |
 | ----------------------- | ----------------------------------- |
 | Default                 | Unread Messages in Primary Category |
 | Important First         | Unread Important Messages           |
 | Unread First            | Unread Messages                     |
 | Starred First           | Unread Important Messages           |
 | Priority Inbox          | Unread Important Messages           |

# Google Inbox
Google Inbox works differently to Gmail in that it bundles messages together into categories and groups. Wavebox supports the two most common unread & notification behaviours. Here's how you can change them...

1. Open your Wavebox account settings, but right clicking on your account in the left-toolbar and clicking account settings
 ![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_google_unread_counts_setup5.png)

2. Find the **Unread Mode** setting under the Google Inbox heading
 ![](https://github.com/wavebox/waveboxapp/raw/master/.github/kb_google_unread_counts_setup6.png)

3. You can select one of three behaviours from here
  * **All Messages**: this will count every message in your inbox as unread (even the ones you've read!)
  * **Unread Messages**: the will count every messages in your inbox that has not yet been opened
  * **Unread Unbundled Messages**: this will count every unread message in your inbox that is not in a bundle (for example you may have emails that go into the promotions bundle, or Purchases Bundle). This is similar to the behaviour that the Google Inbox iOS and Android apps use
