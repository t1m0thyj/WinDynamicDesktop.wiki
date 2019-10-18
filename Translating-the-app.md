# Translating message strings
Translations for WinDynamicDesktop are managed online using Zanata. Follow these steps to translate the app into your own language:
1. Sign into [Zanata](https://translate.zanata.org/) or create an account.
1. Select your language from [this list](https://translate.zanata.org/languages), then click "Join Team" and request to be a translator.
1. Wait for your join request to be approved in order to have permissions to edit translations.
1. Select the newest version of WinDynamicDesktop from [here](https://translate.zanata.org/project/view/windynamicdesktop).
1. Select your language in the list on the left, then click on "messages" on the right and start translating.

# Testing new translations
![image](https://user-images.githubusercontent.com/22344007/66880557-6c6eae00-ef91-11e9-86a2-a4b07f02bc14.png)
1. Select your language in Zanata, then click the arrow next to "messages" to open the dropdown menu.
1. Right-click on the "Download translated [.po]" link and select "Copy Link Location".
1. Select "More Options" -> "Edit Configuration File" from the WinDynamicDesktop system tray menu (see image below).
1. Look for a line in the config file that says `"language": "XXX"` (where XXX is the ID of the language you currently have selected).
1. Replace XXX with the link you copied in step 2. The line should now look something like this: `"language": "https://translate.zanata.org/rest/file/translation/windynamicdesktop/1.0.0/es-ES/po?docId=messages"`.
1. Save the config file and restart WinDynamicDesktop. Now every time you restart the app, it will automatically download the latest translation from Zanata and use it.
1. To revert this change after you are done testing the translation, change the language using the "Select Language" dialog.

![image](https://user-images.githubusercontent.com/22344007/66880667-df782480-ef91-11e9-9b31-251291ef3c92.png)