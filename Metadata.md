# What metadata does LingView display?

On this page, "metadata" refers to information about an ELAN or FLEx document other than the transcription and annotations themselves. 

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
To add or edit any of the following metadata, run `node preprocess/edit.js unique_id` (where unique_id is replaced with a particular document's unique id) from the terminal, while in the LingView project's root directory, and follow the prompts. 
- The filename of the **audio**, if any. Right now this option is only available for ELAN files, not FLEx. 
- The filename of the **video**, if any. Right now this option is only available for ELAN files, not FLEx. 
- The **title**.
- A **description**, where you can add a summary and/or anything that doesn't fit neatly within the other metadata fields. If you choose to edit the description, you'll be redirected to your default text editor. Unfortunately, it's common for the default to be an editor with a very steep learning curve, like Vim. If this happens to you, do an internet search (e.g. "how do I quit vim") to learn the commands you need. 
- The **genre**, which may be "Fiction", "Nonfiction", or unspecified. To add your own genres, you may edit the edit.js file. 
- The **author**.
- The **glosser** who provided a linguistic analysis.
- The **date of creation**. For example, the date an interview was recorded, or the date a story was written. 
- The **source**. For example, the fieldwork trip on which an interview was conducted, or the volume in which a story was published. 
- For source files that include timing information (ELAN files and some .flextext files), LingView can also use info about **associated media** (audio or video) to help it know which files to display. 