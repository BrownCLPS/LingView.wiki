There are many ways to publish your LingView website to the internet. You can use GitHub's "Pages" feature, run your own server, use a cloud provider like Azure or AWS, or your institution may have a server that you can use. 

# Which option is best for me?

In most cases, we recommend **GitHub Pages**, because it's free, reasonably beginner-friendly, and can be set up quickly. If your LingView site has files larger than 1 MB, such as videos or WAV files that are more than a few seconds long, you will also need a file hosting service such as Google Drive. Everything you publish on GitHub Pages is available to the public, so you shouldn't use it if your LingView site contains confidential information. 

Publishing a website from **your own server** requires more technical expertise, so we don't recommend it unless you are already comfortable with server administration. If you configure your server improperly or fail to keep it up to date, you risk exposing yourself to data leaks and unauthorized file edits, and your server might be used by evildoers to distribute malware. (However, running a _local server_ to test LingView on your own computer is perfectly safe.) Your LingView site is only available while your server computer is powered on and connected to the internet. Also, for security, most home and office networks only allow communications that are initiated by computers _inside_ the network. This means that unless you change your network configuration, your LingView site will only be available to computers on your home or office network, not to the outside world.

If you can pay for publishing, and if GitHub Pages doesn't meet your needs, then consider **Amazon Web Services**, **Microsoft Azure**, or another **cloud service provider**. These services give you almost as much control as running your own server, they require somewhat less technical expertise, and they're designed to help you avoid common security mistakes. However, if you stop paying your subscription, your LingView website will become unavailable, so this option is poorly suited for long-term projects with uncertain funding. 

Most large institutions (universities, etc.) have their own servers, with technical staff who configure the servers and keep them running. If your institution allows it, you can publish your LingView website for free using one of **your institution's servers**, and your institution's technical staff may be available to guide you. If your project involves confidential information, your institution's technical staff can probably help you set up access controls to make it available to your research team without making it available to the public. For security reasons, most institutions won't give you full control of the server, so you'll have to rely on the technical staff to perform certain tasks for you, such as installing software and changing access permissions for files. In our experience, this can unfortunately result in long delays with setting up and updating the LingView site, especially if you want to make changes or customizations to the LingView software. 

# Using GitHub Pages

Here's how to publish your LingView website on [GitHub Pages](https://pages.github.com). 

Lingview uses the `webpack` command to pack your annotations and media and its computer code into a functioning website. You need to run this program once for LingView's content to load at all, and again after each time you make changes in order for your changes to show up on your LingView site. You can run webpack manually on your own computer, which is simpler to set up, or you can configure GitHub to automatically run it for you each time.

If you have any files larger than 1 MB, see the end of this section for special instructions. 

## Method #1: Run webpack on your computer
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
If you have files larger than 1 MB, GitHub won't let you add them directly. Unfortunately, GitHub Pages [doesn't work](https://github.com/git-lfs/git-lfs/issues/2725) with [Git Large File Storage](https://git-lfs.github.com/), so you will need an alternate way to store your large files. We recommend Google Drive, which is what we use on our own LingView pages. 

Here's how it works (more detailed steps coming soon): 
- put the media files in your Google Drive folder, with link sharing enabled
- tell LingView where to find your Google Drive folder by saving its URL as an environment variable named `GDRIVE_MEDIA_FOLDER_ID`. Here's a decent [tutorial](https://linuxhint.com/bash-environment-variables/#:~:text=In%20a%20Bash%20environment%2C%20there,Local%20Variables) on environment variables; apologies for the ads! 
- When LingView looks for media files, if it can't find a matching audio/video file in data/media_files, it looks in Google Drive.