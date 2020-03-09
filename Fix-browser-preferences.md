# The problem
Trying to open LingView, you go to the index.html file and choose "Open with... Safari" or another browser. The blue title bar with "LingView" and "Index of Texts" appears, but everything below it is blank. 
![Everything below the title bar is blank](https://user-images.githubusercontent.com/19783656/44681273-29105380-aa0e-11e8-9166-cf242135af95.png)

# Try this first
Sometimes the LingView page is just slow. Wait 60 seconds to see if it finishes loading. 

# The fix
This problem occurs because LingView relies on several other files in addition to the index.html file. For security reasons, modern browsers (including Safari, Firefox, and Chrome) prevent html webpages from loading any other files from your computer. By changing your browser preferences, you override the default behavior and let LingView access the necessary files (which are js/bundle.js, js/text_sync.js, data/index.json, and data/database.json). This is safe to do as long as you trust LingView and any other html pages that you download and open from your computer. Otherwise, [here's the risk](https://www.mozilla.org/en-US/security/advisories/mfsa2019-21/#CVE-2019-11730). 

If you're not willing to change this security setting, you can get around this issue by running a local server.

## In Firefox
1. Open a new tab in Firefox.
2. Type `about:config` into the URL bar.
3. Click "Accept the risk and continue".
4. In the search box, type `file_unique`.
5. Change `privacy:file_unique_origin` to *true*.
6. Restart Firefox for your changes to take effect. 

## In Safari
To view your local LingView site in Safari, you need to change your preferences for Safari. 

1. In the menu bar, go to Safari > Preferences. Go to the "Advanced" tab and turn on the checkbox for "Show Develop menu in menu bar". 
![Open Safari preferences](https://user-images.githubusercontent.com/19783656/44681274-29105380-aa0e-11e8-9f78-442db8e185c7.png)
![Enable develop menu in preferences](https://user-images.githubusercontent.com/19783656/44681660-3a0d9480-aa0f-11e8-842b-22f9bab6615f.png)

2. On the Develop menu, click "Disable Local File Restrictions". 
![Disable local file restrictions](https://user-images.githubusercontent.com/19783656/44681271-2877bd00-aa0e-11e8-803e-be4ebb724f12.png)

3. Reload the page. When the page is done loading, you'll see an index that lists all the stories that you have on LingView. Hooray! 
![Page reloads correctly](https://user-images.githubusercontent.com/19783656/44681272-29105380-aa0e-11e8-9857-d8526bcd996f.png)
