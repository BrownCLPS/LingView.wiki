There are many ways to publish your LingView website to the internet. You can run your own server, use a cloud provider like Azure or AWS, use GitHub's "Pages" feature, or your institution may have a server that you can use. 

# Which option is best for me?

In most cases, we recommend **GitHub Pages**, because it's free, reasonably beginner-friendly, and can be set up quickly. However, GitHub Pages can be more complicated to use if your LingView site has large files (e.g. long HD videos). If your LingView site will have large files, you might want to try out LingView on GitHub Pages with only a few, smaller files, and then transition to a different way of publishing your site before you upload the larger files. Also, everything you publish on GitHub Pages is available to the public, so you shouldn't use it if your LingView site contains confidential information. 

Running **your own server** requires more technical expertise, so we don't recommend it unless you are already comfortable with server administration or unless you need special features like confidentiality. You can run a server on your own computer, but then your LingView site will only be available while your computer is powered on and connected to the internet. Also, for security, most home and office networks only allow communications that are initiated by computers _inside_ the network. This means that unless you change your network configuration, your LingView site will only be available to computers on your home or office network, not to the outside world. 

If you can pay for publishing, and if GitHub Pages doesn't meet your needs, then consider **Amazon Web Services (AWS)**, **Microsoft Azure**, or another **cloud service provider**. These services give you additional control compared to GitHub Pages, and they are extremely reliable, meaning that your LingView website will almost always be available to anyone who wants to view it. However, if you stop paying, your LingView website will become unavailable, so this option is poorly suited for long-term archival projects with uncertain funding. Using these services requires more technical expertise than GitHub Pages, but less than running a server on your own computer. 

Most large institutions (universities, etc.) have their own servers, with technical staff who configure the servers and keep them running. If your institution allows it, you can publish your LingView website for free using one of **your institution's servers**, and your institution's technical staff may be available to guide you. If your project involves confidential information, your institution's technical staff can probably help you set up access controls to make it available to your research team without making it available to the public. For security reasons, most institutions won't give you full control of the server, so you'll have to rely on the technical staff to perform certain tasks for you, such as installing software and changing access permissions for files. In our experience, this can unfortunately result in long delays with setting up and updating the LingView site, especially if you want to make any changes or customizations to the LingView software. 

# Using GitHub Pages

Here's how to publish your LingView website on [GitHub Pages](https://pages.github.com). 

Lingview uses the `webpack` command to pack your annotations and media and its computer code into a functioning website. You need to run this program once for LingView's content to load at all, and again after each time you make changes in order for your changes to show up on your LingView site. You can run webpack manually on your own computer, which is simpler to set up, or you can configure GitHub to automatically run it for you each time.

## Method #1: Run webpack on your computer
1. Install your fork of the repository to your computer (download it, download Node and NPM, and then run `npm install`). 
2. Edit the `.gitignore` file so that it only contains `node_modules/` and `.idea/`. Delete everything else from this file. 
3. Do `npm run webpack`. 
4. Commit and push your changes. 
5. In GitHub, click on the Settings tab and scroll down to the GitHub Pages section. Then select the master branch source and click on the Save button. 
6. Your LingView website is now published! Go to http://username.github.io/LingView (where "username" is replaced by your username) to view it and make sure everything is working. 
7. To make further changes to your LingView website: Make the changes on your computer, then do `npm run webpack`. If you want to, you may test your changes by opening the `index.html` file in your browser. Finally, push your changes to GitHub (on the master branch) to make them appear on your site.  

## Method #2: Run webpack automatically in GitHub
(Instructions coming soon.)