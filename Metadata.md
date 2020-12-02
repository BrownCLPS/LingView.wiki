# What metadata does LingView display?

The website can show metadata for each story, including title, author, description, and other fields. On this page, "metadata" refers to all that information about an ELAN or FLEx document other than the transcription and annotations themselves. 

Want more metadata than what's listed here? Contact [kalinda.pride@gmail.com](mailto:kalinda.pride@gmail.com) to request it as a feature. 

## From ELAN
If you input these pieces of information into ELAN, they will be automatically displayed by LingView after processing the ELAN file:
- **Name** for each tier (e.g. "Spanish translation", "speaker 1 transcription", "gloss", "part of speech"). 
- **Language** for each tier (often an ISO code). 
- **Speaker name** for each tier. 
- The **display order** for tiers. ELAN stores this information in a .pfsx file with the same name as the .eaf file. If you omit the .pfsx file from LingView's elan_files directory, LingView will use a default order instead. 
- **Hidden tiers**,  which are completely omitted from the LingView output. ELAN stores this information in a .pfsx file with the same name as the .eaf file. If you omit the .pfsx file from LingView's elan_files directory, LingView won't omit any tiers. 
- The **filename** (shortened) becomes the default document title. 
- The **URI** of this ELAN file, for example "1ed3d641-acd9-4466-811d-17c8ed59844c", becomes its unique ID within LingView. 
- LingView can also use ELAN's info about **associated media** (audio or video) to help it know which files to display. 

## From FLEx
If you input these pieces of information into FLEx, they will be automatically displayed by LingView after processing the FLEx file:
- A **title** in each of the document's languages. If none is specified, a shortened version of the **filename** will be used. 
- A **source** description in each of the document's languages. 
- **Languages** used in the document (often ISO codes). 
- **Speaker name** for each speaker. 
- The **URI** of this FLEx file, for example "1ed3d641-acd9-4466-811d-17c8ed59844c", becomes its unique ID within LingView. 

## From the `edit.js` script

Metadata can be added or changed using the `edit.js` script. To use this script, first open `index.html` in your browser, navigate to the story you want to edit, and locate the unique ID associated with that story. This is a 36-character string found at the end of the story URL. For example, for URL `https://brownclps.github.io/LingView/#/story/97b8ab3b-d2a5-428a-aa68-0aa304ba1c44`, the ID is `97b8ab3b-d2a5-428a-aa68-0aa304ba1c44`.

With this unique ID copied to your clipboard, return to your terminal and type the following command: `node preprocessing/edit.js unique_id` where `unique_id` is replaced with the 36-character ID. This script shows a multiple-choice question, allowing you to choose what category you want to edit, for example `title`, `description`, `genre`, etc. It will ask you to confirm the changes. After editing the file, run `npm run quick-build` so that the changes will appear on the LingView site.

# Media files
LingView uses a mix of strategies to know which media files to display for each ELAN or FLEx file. Here's what LingView does each time you rebuild it:
1. Try to use the same media file(s) as the last time LingView was rebuilt. If you run the edit.js script, there's an option to change what media files are used in this step. If that doesn't work, keep looking...
2. Try to use the media file name(s) that are referenced by the ELAN or FLEx file. To see which media files are referenced by an ELAN file, you can open it in ELAN and then go to \textsf{Edit $\rightarrow$ Linked Files...} If a media file is referenced, but LingView can't find it in the `data/media_files` directory, keep looking... 
3. Look for media file(s) with the same filename as the ELAN or FLEx file. For example, if the ELAN file is named `Kuke_chiste.eaf`, look in `data/media_files` for a file named `Kuke_chiste.mp3`. LingView usually tries multiple variants of the filename. For example, if LingView is looking for a video file, and the ELAN file is named `Kuke_chiste.new.eaf`, LingView will try `Kuke_chiste.new.mp3`, `Kuke_chiste.new.wav`, `Kuke_chiste.mp3`, and `Kuke_chiste.wav`. 
4. Give up. Print a message saying that LingView failed to find the media files for this text. 