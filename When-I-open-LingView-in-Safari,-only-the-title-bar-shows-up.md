# The problem
Trying to open LingView, you go to the index.html file and choose "Open with... Safari". The blue title bar with "LingView" and "Index of Texts" appears, but everything below it is blank. 

# Try this first
Sometimes the LingView page is just slow. Wait 60 seconds to see if it finishes loading. 

# The fix
To view your local LingView site in Safari, you need to change your preferences for Safari. 

1. In the menu bar, go to Safari > Preferences. Go to the "Advanced" tab and turn on the checkbox for "Show Develop menu in menu bar". 

2. On the Develop menu, click "Disable Local File Restrictions". 

3. Reload the page. When the page is done loading, you'll see an index that lists all the stories that you have on LingView. Hooray! 

# Behind the scenes
This problem occurs because LingView relies on several other files in addition to the index.html file. For security reasons, some browsers (including Safari and Chrome) prevent html webpages from loading any other files from your computer. By changing your Safari preferences, you override the default behavior and let LingView access the necessary files (which are js/bundle.js, js/text_sync.js, data/index.json, and data/database.json). This is safe to do as long as you trust LingView and any other html pages that you download and open from your computer. 