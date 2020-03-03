# Preprocessing errors

This page is a guide to some of the errors you might see in the terminal when you run the preprocessing scripts, and what you can do about them. 

## ERROR: no linked audio or video
When running `preprocessing/rebuild.js`, you might see output like the following: 

`❌  ERROR: kuke_chiste.eaf has no linked audio or video in the media_files directory. It will be processed as an untimed file and no audio, video, or time alignment will be displayed on the site.`

This means that LingView thinks there ought to be an audio or video file for the `kuke_chiste.eaf` file, but it wasn't able to find one. 

To fix this, put the .mp3 or .mp4 file in the media_files directory and rename it to match the ELAN file's (or FLEx file's) name, for example, `kuke_chiste.mp3`. Then run the `preprocessing/rebuild.js` script again. 

If you'd rather not use a matching file name, or if you want to use a different file type such as .wav, there are two other ways to fix the error. In either case, start by putting your audio or video file in the media_files directory. Then option 1 is to open the ELAN file, choose Edit and then Linked Files from the menu, and locate the file you just placed in the media_files directory. Option 2 is to use the edit.js script, which will prompt you for the name of your audio or video file. Finally, after either option, run the `preprocessing/rebuild.js` script again. 

If you don't want to give LingView an audio or video file right now, you can safely ignore the error. 

## TypeError: Cannot read property of undefined
While running any of the preprocessing scripts, you might see output like the following: 

```
events.js:160
      throw er; // Unhandled 'error' event
      ^
TypeError: Cannot read property 'Symbol(Symbol.iterator)' of undefined
    at getParagraphSentences (C:\Users\Kalinda\Desktop\GitHub\LingView\preprocessing\flex_utils.js:21:31)
    at Object.getDocumentFirstWord (C:\Users\Kalinda\Desktop\GitHub\LingView\preprocessing\flex_utils.js:5:25)
    at preprocessText (C:\Users\Kalinda\Desktop\GitHub\LingView\preprocessing\preprocess_flex.js:303:50)
```

and so on. 
This error occurs when...