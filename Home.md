# GBA Demo Site Instructions
## Purpose
These instructions allow you to embed your own project on a GitHub pages website, similar to that found on https://gbagt.org/. Your site will look like https://cs2261-gt.github.io/gba_demo_site/ 
![demo_site_preview](https://github.com/user-attachments/assets/e7269289-79b7-4ca3-aebf-157dbb994860)

## Procedure
This tutorial assumes you already have a GitHub account and at least a small amount of knowledge about how to work with git/GitHub. If that is new to you, I suggest you go through the "Quickstart" section of GitHub's documentation before proceeding: https://docs.github.com/en/get-started 

1. To begin creating your demo site, visit https://github.com/cs2261-gt/gba_demo_site
2. Click "Fork" to create your own copy of the repository.
    - During the forking process, _you can give your copy of the repository a different name from the default_, I suggest you pick something better than the default. **This will be the end of the URL that GitHub pages will create and host for you.**

    ![demo_site_preview_forking](https://github.com/user-attachments/assets/87bb6c24-5ad1-42dd-96b9-81a298ee0671)

3. Once your fork is created, you should be on its main repository page.
4. Now click on the "Settings" button for this new forked repository.
4. In the settings menu, find "Pages".
![pages_settings](https://github.com/user-attachments/assets/d79a4b4d-5f75-4e52-9bdb-c06ccc4062ae)

6. Now, in the "Branch" dropdown within the Pages settings, pick "main" then click "Save"
![pages_branch_settings](https://github.com/user-attachments/assets/3f06d1e6-6ecd-4856-840b-5ee61bd2b9a3)

7. Wait a minute or two after the settings have been saved, then refresh this same settings/pages page (just click the refresh button in your browser).
8. You should now see that your cloned site is live with a URL:
![pages_success](https://github.com/user-attachments/assets/f6ad3165-6a4c-424e-87ae-e700599ad89c)

9. Now you just have to replace the my_project.gba with _your_ my_project.gba and the my_project.png with a 240x160px image you want to use as a preview of your project.
    - Getting the screenshot is easy, since mGBA can take a screenshot for you (**Audio/Video -> Take Screenshot**) -- just make sure you rename it exactly "my_project.png"
    - Uploading your replacement image and gba files are as simple as dragging them onto the homepage for your repository on GitHub. This should upload the files and prepare a commit for you -- all you have to do is click "Commit changes"
10. After replacing the image and gba file with those for your project, a few minutes later, your site should be updated to show off all your hard work -- congrats!
11. If you want to modify the HTML / JavaScript to make the site your own from that point, please feel free! With git, you can always go back to a previous state if you mess something up.