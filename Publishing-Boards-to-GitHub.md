### Table of Contents
* [Table of Contents](#table-of-contents)
* [Steps](#steps)
  * [Step 1: Publish any custom music you've created to Google Drive](#step-1-publish-any-custom-music-youve-created-to-google-drive)
  * [Step 2: Clean up your board's directory](#step-2-clean-up-your-boards-directory)
  * [Step 3: Create a fork of the fortunestreetmodding.github.io repo](#step-3-create-a-fork-of-the-fortunestreetmodding-github-io-repo)
  * [Step 4: Create a Pull Request with your new content](#step-4-create-a-pull-request-with-your-new-content)
* [Conclusion](#conclusion)
* [Next Steps](#next-steps)

## Steps
### Step 1: Publish any custom music you've created to Google Drive 
If you haven't done so already, please follow the steps in the following guide to create a music .zip archive and upload it to Google Drive:

* [Publishing Custom Music to Google Drive](https://github.com/FortuneStreetModding/fortunestreetmodding.github.io/wiki/Publishing-Custom-Music-to-Google-Drive).

If your board does not use custom music, then you can skip directly to Step 2.

### Step 2: Clean up your board's directory.
Now that the music files are in Google Drive, you can remove those from the directory. The background is also hosted elsewhere, so you can remove those files too. When finished, you should be left with the following files:

* any number of `.frb` files representing your board states
* a matching number of `.webp` files, which are screenshots of each board state
* a `.yaml` descriptor file
* a `.png` board icon file

> [!NOTE]
> If you've got the files from a background present as well, or if you are making a background to go along with your board, you might have another `.webp` file that is a thumbnail for the background, and/or `.png` files that have filenames containing `ui_turnlot` in them. These files should be discarded -- we only want to keep files that are specific to your board.

### Step 3: Create a fork of the fortunestreetmodding.github.io repo.
* If you do not have a Github account, create one and log into it.
* Go to the following repo (https://github.com/FortuneStreetModding/fortunestreetmodding.github.io) click the Fork button in the upper-right corner of the repository.

![image](https://github.com/FortuneStreetModding/fortunestreetmodding.github.io/assets/26412802/43f11245-3ee5-4db2-8973-a5b070a26d37)

* You should see a message stating that you are creating a fork in your personal account. Click **Create fork**.

![image](https://github.com/FortuneStreetModding/fortunestreetmodding.github.io/assets/26412802/94b3c7cd-86b3-4a0a-9924-e6c74e4a1145)

* You are now ready to move onto Step 4!

![image](https://github.com/FortuneStreetModding/fortunestreetmodding.github.io/assets/26412802/39137ebd-b23b-409d-9e83-08d7c6391f76)

### Step 4: Create a Pull Request with your new content
* Go to your fork of the `fortunestreetmodding.github.io` repository that you created in Step 3, and navigate to the `_maps` subdirectory.
* Drag and drop your board's folder onto the web browser.
* Fill out the `Add files via upload` box with `New Map: <Board Name>`.
* Click the button next to **Create a new branch for this commit and start a pull request**.
* Click Commit Changes.

A Pull Request should now be open for your new board!

### Step 5: Respond to the Custom Street Board Submission Form
Please answer the questions about the board you created in the form at the link below.
* Custom Street Board Submission Form Link: https://forms.gle/T3qqNMqPAbHut3pk7

## Conclusion
Uploading your content is not that difficult, the process just takes some getting used to. If you have trouble, please feel free to reach out on the Custom Street Discord server! We're always happy to help.

## Next Steps
If you need help with anything, feel free to reach out! The best place to reach out is on Discord: there are several active communities that can help with the various aspects of mod-making.
* **Custom Street on Discord:** https://discord.gg/DE9Hn7T
* **Brawl Knowledge Compendium** *(for help with BrawlCrate)*: https://discord.gg/s7c8763
* **For the latest Fortune Street modding tools:** https://github.com/FortuneStreetModding