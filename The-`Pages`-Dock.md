The 'Pages' dock shows you a list of all the folders and pages in your project, just as they appear on your hard drive.

These pages formulate your site.

You can use this dock to quickly organise and navigate pages in your project.

![Example layout of pages](https://user-images.githubusercontent.com/50697488/190933923-448083ff-f48e-4048-bf94-625d5f0c59a2.png)


# Opening a page

To open a page, simply click it in the Pages dock. It will be loaded, and will become the active document.

If the page is already open in the editor, it will just become the active document.

Clicking on a folder will have no effect.

# Creating a new Page

Initially in a new project there is one page titled `index.html`.

To create a new one, right-click in the dock and select `New Page`.

![Screen Shot 2022-09-19 at 01 09 49](https://user-images.githubusercontent.com/50697488/190933956-26eaaab4-540a-4d5d-9380-313229b7d49b.png)


You'll be prompted to provide a name for your new page.

![Screen Shot 2022-09-19 at 01 10 41](https://user-images.githubusercontent.com/50697488/190933977-a79365e0-d179-44c4-a6d9-264633dee68d.png)

Assuming you've provided a valid name, the file will be created. It's visible in the Pages dock, and it will automatically be opened in the editor.

# Deleting a Page

Right click on the page you wish to delete and select `Delete Page`.

> Be aware that this does not currently update references to assets or links between pages.

<!-- Deleting a page will also delete any JavaScript graph files associated with this page. -->

# Renaming

Documents and folders can be re-named by right-clicking on them and selecting `Rename`.

> Be aware that this does not currently update references to assets or links between pages.

# Creating a new Folder

To create a new folder, right-click in the Pages dock and select `New Folder`.

Provide a name.

# Moving a page

If your project has multiple folders, you can move a page from one folder to another via simply dragging a page into the desired location, or by cut and paste.

You can also drag folder to move them in the same way.

![Screen Shot 2022-09-19 at 01 12 01](https://user-images.githubusercontent.com/50697488/190934022-4da54e2a-5e55-4069-8237-765b6a8b01cf.png)

You'll note when dragging a page or a folder that some locations may not highlight, suggesting that they are not valid locations for the re-location. 

i.e this may occur when you attempt to drag a folder into itself.

Sometimes after moving something the dock doesn't update ;

# Refreshing the Pages dock

We discourage you from manually delete or move files from the disk outside of the editor, as this can cause de-sync problems with the project/editor.

However, should the Pages dock not appear to show the correct list of files, you can refresh the list by right-clicking in the dock and selecting `Refresh list`.

# Revealing the pages in finder

Right click on the page you want to reveal in finder and select `Show in file browser`.

The folder that holds the page *should* be opened in the file browser.

![Screen Shot 2022-09-19 at 01 13 16](https://user-images.githubusercontent.com/50697488/190934060-e39943bf-7b7b-4607-a381-10732efd7c69.png)

As an alternate method, if this method should fail for any reason, is to open show the project folder in the file browser (`Project Docks > Show in file browser`), then navigate to the `HTML` directory inside where you can locate your pages.

# Opening the file in a web browser

Not to be confused with the live server, this will open the source file with a browser.

Use the live server to view the page as you're making changes to see how they appear in a real browser in real time.

Right click on the page you want to open in a web browser and select `Open with web browser`.

The page *should* be opened in the default web browser.

Again, if this should not work the method mentioned above can be used to locate the file in the `HTML` directory and open it in a web browser manually.

# Choosing a startup page

A page may be selected to be loaded straight away when the project is opened. By default, this is `index.html`.

Right click on the page you want to be the startup page and select `Set as startup page`.


