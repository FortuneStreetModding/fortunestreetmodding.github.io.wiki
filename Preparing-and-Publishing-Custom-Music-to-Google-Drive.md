### Table of Contents
* [Prepare your .zip music bundle](#prepare-your-zip-music-bundle)
* [Upload your music to Google Drive](#upload-your-music-to-google-drive)
* [Add the download link to your Map Descriptor (.yaml) file.](#add-the-download-link-to-your-map-descriptor)
* [Add the music to your Descriptor file, if you haven't already](#add-the-music-to-your-descriptor-file-if-you-haven't-already-done-so)
* [Fin!](#step-5-fin)

This guide walks you through the steps to create a `.zip` music bundle, and upload it to Google Drive. GDrive is used as a backup when the primary download link does not work, as well as simply a method of getting the music bundle to us to upload to the primary server.

We hope to automate this process to some degree in the future, but in the meantime, this guide is intended to help you through the process of doing this manually.

> [!WARNING]
> Please be mindful of music copyright when creating music for your board. Distributing licensed music is a no-no, so please refrain from doing so. Even if the legal aspect of it does not apply to you, people who want to stream to platforms like Twitch will not appreciate having sections of their VODs muted because you used a copyrighted song. So please keep this in mind when configuring music for your board.

### Prepare your .zip music bundle
* Create your custom music, if you have not done so already. If you need guidance on this, please see our guide called [Creating and Adding Custom Music to your Board](https://github.com/FortuneStreetModding/fortunestreetmodding.github.io/wiki/Creating-and-Adding-Custom-Music-to-your-Board).
* Gather your custom music ( `.brstm`)  files and zip them together. Name this zip file `<board_name>.music.zip`, where `<board_name>` matches the folder name containing your actual board files.

### Upload your music to Google Drive
* Upload the `.zip` file to Google Drive.
* In Google Drive, right-click the `.zip` file and click **Get Link**.
* Go to https://sites.google.com/site/gdocs2direct/ and paste your link in. 
* Copy the resulting output link. 
* Inspect this link. If it does not contain the string `&confirm=1`, add it to the end of the link, and copy it again. It is now in the format we are looking for.

### Add the download link to your Map Descriptor (.yaml) file.
* Open your `.yaml` Descriptor file and add the link you copied at the end of Step 1. The format should look like so, but be sure to swap in your own link:

```yml
music:
  download: https://drive.google.com/uc?export=download&id=<some_id_value_here>&confirm=1
```
### Add the music to your Descriptor file, if you haven't already
This was covered in the guide called [Creating and Adding Custom Music to your Board](https://github.com/FortuneStreetModding/fortunestreetmodding.github.io/wiki/Creating-and-Adding-Custom-Music-to-your-Board). Please follow the steps in that guide for assistance in fulfilling this step.

### Fin!
Once you have reached this point, you're good to go! Try loading the bundle into CSMM and giving it a go in-game. 

### Next Steps
If you need help with anything, feel free to reach out! The best place to reach out is on Discord: there are several active communities that can help with the various aspects of mod-making.
* **Custom Street on Discord:** https://discord.gg/DE9Hn7T
* **For the latest Fortune Street modding tools:** https://github.com/FortuneStreetModding
* **Additional Fortune Street discussion:** https://gamefaqs.gamespot.com/boards/632973-fortune-street