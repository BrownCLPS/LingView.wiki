There are many ways to publish your LingView website to the internet. You can use GitHub's "Pages" feature, run your own server, share your LingView directory, use a cloud provider like Azure or AWS, or your institution may have a server that you can use. 

# Which option is best for me?

In most cases, we recommend **GitHub Pages**, because it's free, reasonably beginner-friendly, and can be set up quickly. See the next section for instructions. If your LingView site has files larger than 1 MB, such as videos or WAV files that are more than a few seconds long, you will need to host those files separately on YouTube, your own file server, or your institution's servers. If you need a file server and can pay for one, **Linode Object Storage** is a decent $5/month option. Everything you publish on GitHub Pages is available to the public, so you shouldn't use it if your LingView site contains confidential information. 

To share your LingView website with specific people, you can email them a **zipped folder** or share your LingView directory using a service like Dropbox. First, check that LingView is working correctly on your computer by opening your copy of the `index.html` file. Then send your entire LingView directory to the recipient. (Or, if you want to send them a smaller directory and you don't need them to be able to change and rebuild their copy, you can instead run `npm run bundle` and send your `bundle` directory to the recipient.) The recipient can download your LingView directory to their computer, unzip it (if it was zipped), and then open the `index.html` file to view your LingView website. Unlike the other methods described here, the recipient won't see any changes you make to your LingView site unless they download an updated copy of your LingView directory. 

Publishing a website from **your own server** requires more technical expertise, so we don't recommend it unless you are already comfortable with server administration. However, it might be useful for "publishing" a confidential LingView website so that it can be viewed by other computers on your home or office network, without making it available to the public. 

If you can pay for publishing, and if GitHub Pages doesn't meet your needs, then consider **Amazon Web Services**, **Microsoft Azure**, or another **cloud service provider**. These services give you almost as much control as running your own server, they require somewhat less technical expertise, and they're designed to help you avoid common security mistakes. Expect to pay $5-$10/month for a basic server, or up to $100/month if you have many hours of video. Of course, your LingView website will become unavailable if you stop paying your subscription.

Most large institutions (universities, etc.) have their own servers, with technical staff who configure the servers and keep them running. If your institution allows it, you can publish your LingView website for free using one of **your institution's servers**, and your institution's technical staff may be available to guide you. If your project involves confidential information, your institution's technical staff can probably help you set up access controls to make it available to your research team without making it available to the public. For security reasons, most institutions won't give you full control of the server, so you'll have to rely on the technical staff to perform certain tasks for you, such as installing software and changing access permissions for files. In our experience, this can unfortunately result in long delays with setting up and updating the LingView site, especially if you want to make changes or customizations to the LingView software. 

# Using GitHub Pages

Here's how to publish your LingView website on [GitHub Pages](https://pages.github.com). 

Lingview uses the `quick-build` command to pack your annotations and media and its computer code into a functioning website. You need to run this program once for LingView's content to load at all, and again after each time you make changes in order for your changes to show up on your LingView site. You can do this on your own computer, which is simpler to set up, or you can configure GitHub to automatically do it for you.

If you have any files larger than 1 MB, see the end of this section for special instructions. 

## Method #1: Run `quick-build` on your computer
1. Create your own LingView repository on GitHub. You can do this by clicking the "Fork" button in the top right corner of the BrownCLPS/LingView repository. Or, if you already have LingView on your computer, you can create an empty repository on GitHub and then upload the files from your computer. 
2. If you haven't already, install your LingView repository to your computer (download it, download Node and NPM, and then run `npm install`). 
3. Edit the `.gitignore` file so that it only contains `node_modules/` and `.idea/`. Delete everything else from this file. 
4. Do `npm run webpack`. 
5. Commit and push your changes. 
6. In GitHub, click on the Settings tab and scroll down to the GitHub Pages section. Then select the master branch source and click on the Save button. 
7. Your LingView website is now published! Go to http://username.github.io/LingView (where "username" is replaced by your username) to view it and make sure everything is working. 
8. To make further changes to your LingView website: Make the changes on your computer, then do `npm run webpack`. If you want to, you may test your changes by opening the `index.html` file in your browser. Finally, push your changes to GitHub (on the master branch) to make them appear on your site.  

## Method #2: Run webpack automatically in GitHub
_**Note**: This section is a draft. It may contain errors. If it doesn't work for you, please tell kalinda.pride@gmail.com and then use Method #1 instead._ 
1. Create your own LingView repository on GitHub. You can do this by clicking the "Fork" button in the top right corner of the BrownCLPS/LingView repository. Or, if you already have LingView on your computer, you can create an empty repository on GitHub and then upload the files from your computer.
2. If you haven't already, install your LingView repository to your computer (download it, download Node and NPM, and then run npm install).
3. Save a copy of your `.gitignore` file to your desktop.
4. Edit your `.gitignore` file so that it only contains the following two lines: 
```
node_modules/
.idea/
```
4. Do npm run webpack.
5. Commit and push your changes.
6. Replace your `.gitignore` file with the copy from your desktop, in order to bring back the lines you deleted earlier. Commit and push this change. 
7. To make further changes to your LingView website: Just make the changes. When you push them to the master branch, GitHub will automatically run `preprocessing/rebuild.js` and `npm run webpack` so that your changes will be reflected on the website. If you want to review your changes before publishing them, you should make the changes on your computer, then do `npm run webpack`, and open the index.html file in your browser to review the result. 

## Large Files
If you have files larger than 1 MB, GitHub won't let you add them directly. GitHub suggests its [Large File Storage](https://git-lfs.github.com/) tool when you try to upload large files, but unfortunately that tool [doesn't work](https://github.com/git-lfs/git-lfs/issues/2725) with GitHub Pages. You need to either reduce the size of your files, or host them on a file server. 

### Reducing File Size
You can reduce the size of your audio and video files by changing their file format, decreasing their quality, and/or using shorter-duration files. 

We recommend converting your audio files to .mp3, because it can make them much smaller while preserving good sound quality. However, note that phonetics software like [Praat](https://www.fon.hum.uva.nl/praat/) works only with .wav files, not with .mp3. So, if your audience wants to do their own phonetic analysis of your audio files, consider leaving your files in .wav format. 

Quality: .wav files are usually recorded at "CD quality," which gives good detail and fidelity, even for music with a large range of intensities and frequencies. For speech, which involves a smaller range of frequencies, "CD quality" provides no noticeable benefit over "good quality." "Low quality" recordings of speech are noticeably worse, but still good enough for many linguistic applications. 

| Format | Quality | Size per Minute |
| --- | --- | --- |
| **.wav** | **CD** quality (44.1 kHz sample rate, 16-bit, stereo) | **10 MB** |
| **.wav** | **good** quality for speech (22.05 kHz sample rate, 16-bit, mono) | **2.5 MB** |
| **.wav** | **low** quality for speech (12 kHz sample rate, 8-bit, mono) | **700 kB** |
| **.mp3** | **CD** quality (160 kBps) | **1.2 MB** |
| **.mp3** | **good** quality for speech (128 kBps) | **960 kB** |
| **.mp3** | **low** quality for speech (96 kBps) | **720 kB** |
| **.mp4** | **720p** video, encoded with [H.264](https://en.wikipedia.org/wiki/Advanced_Video_Coding) in ffmpeg or Handbrake | **150 MB** |
| **.mp4** | **240p** video, encoded with [H.264](https://en.wikipedia.org/wiki/Advanced_Video_Coding) in ffmpeg or Handbrake | **24 MB** |
| **.mp4** | **minimum quality** talking head video (may require an encoding that's not available to the public) | **960 kB** |

Sources: 
- [Colin Crawley, "Audio File Size Calculator"](https://www.colincrawley.com/audio-file-size-calculator/)
- [Ursula Hoffman, "Audio -- basic technical information"](https://www.lehman.edu/faculty/hoffmann/itc/techteach/audio/audiotechinfo.html)
- [Wikipedia "Bit Rate"](https://en.wikipedia.org/wiki/Bit_rate)

If necessary, you can further reduce file size by splitting your FLEx or ELAN file into shorter clips, each with its own audio and/or video. You can do this manually (which might be quite cumbersome!), or you may be able to use a [clip media script](https://archive.mpi.nl/forums/t/split-elan-file-including-audio/2434). LingView treats each FLEx and ELAN file as a completely separate document, so there's no built-in support for viewing the clips one after another. To increase the ease of viewing your LingView site, consider [updating each clip's description](https://github.com/BrownCLPS/LingView/wiki/Metadata#from-the-editjs-script) to link to the previous and next clips. 

### Hosting Large Files
_**Caveat:** Each of these file storage methods for LingView may require changes to LingView before it can work. We've only tested LingView with our own institutional servers and with YouTube, not with other methods of file hosting. We hope to improve LingView's compatibility with other file hosting options in the future._

#### Hosting videos on YouTube
LingView currently supports videos hosted from YouTube. To use this feature, you would need to upload a text's video to YouTube and then create a file with ```.youtube``` extension inside ```media_files``` folder. This ```.youtube``` file should contain only 1 line that is the URL to this YouTube video. Ideally, the URL is in the format ```http://``` or ```https://www.youtube.com/watch?v=<YouTube video ID>```. After you provide this file, you can run the ```rebuild.js``` script, and LingView will use the provided URL and display a YouTube video frame on this story's page. A YouTube video will be synced with the timestamps of the text on the story's page, just like videos hosted in other ways. 

This feature is currently under development, so please reach out if you encounter other issues. 

#### Hosting videos on other servers
Alternatively, we recommend hosting your large files on your **institution's servers**, if possible. A paid, cloud-based file server such as **Amazon S3**, **Linode Object Storage**, or **Digital Ocean Spaces** would also work well (typical cost is $5-$10/month). Unfortunately, Google Drive has overall and per-file [rate limits](https://stackoverflow.com/questions/10311969/what-is-the-limit-on-google-drive-api-usage) that make it unsuitable for all but the lowest-traffic LingView websites. LingView isn't currently compatible with videos hosted on YouTube, but we hope to add this feature in the future. 

Here's a rough sketch of how remote file hosting works: 
- Put the media files on your server. Make sure each file has its own URL that you can use to view it over the internet. 
- Tell LingView to look for remote media by setting an environment variable named `MISSING_MEDIA` to `link` (in most cases) or `ignore` (if you've configured your remote file storage to act as part of your computer's file system). Or, you can avoid setting the environment variable, and always rebuild using `npm run quick-build-online` (in most cases) or `npm run quick-build-offline` (if you've configured your remote file storage to act as part of your computer's file system).
- Tell LingView where to find your media by saving your file server URL as an environment variable named `REMOTE_MEDIA_PATH`. If you use GitHub Actions to build your LingView site, make sure to [save this environment variable on GitHub](https://docs.github.com/en/free-pro-team@latest/actions/reference/environment-variables), not only your local machine. 
- When LingView looks for media files, if it can't find a matching audio or video file in `data/media_files/`, it looks for files with a matching name in your remote media path.