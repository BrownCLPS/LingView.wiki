# What metadata does LingView display?

On this page, "metadata" refers to information about an ELAN or FLEx document other than the annotations themselves. For example, a document's author, speakers, and creation date are metadata. The transcription, translation, and gloss are not metadata. 

Want more metadata than what's listed here? Contact [kalinda.pride@gmail.com](mailto:kalinda.pride@gmail.com) to request it as a feature. 

## From ELAN
If you input these pieces of information into ELAN, they will be automatically displayed by LingView after processing the ELAN file:
- **Name** for each tier (e.g. "Spanish translation", "speaker 1 transcription", "gloss", "part of speech"). Required by ELAN.
- **Language** for each tier (often an ISO code, but can be whatever text you want). Optional.
- **Speaker name** for each tier. Optional.
- The **display order** for tiers. ELAN stores this information in a .pfsx file with the same name as the .eaf file. If you omit the .pfsx file from LingView's elan_files directory, LingView will use a default order instead. 
- **Hidden tiers**,  which are completely omitted from the LingView output. ELAN stores this information in a .pfsx file with the same name as the .eaf file. If you omit the .pfsx file from LingView's elan_files directory, LingView won't omit any tiers. 
- LingView can also use ELAN's info about associated media (audio or video) to help it know which files to display. 

## From FLEx
(under construction)

## From the `edit.js` script
(under construction)