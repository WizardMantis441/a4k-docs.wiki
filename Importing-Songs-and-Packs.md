Do you have a song, and you have a chart, but you don't know where to put it? It's pretty easy to do so. This page is dedicated to the process of doing such.

## Step 1 - Making Folders

Go to the Average4k directory by right clicking on the game and clicking `Manage`. After that, click `Browse local files`.

![image](https://i.imgur.com/u6aMwZp.png)

You should now be in the game's directory. Click on the folder labeled `assets`, and then `charts`. Make a new folder, you can name it anything you want.

![image](https://i.imgur.com/916Iy8H.png)

For each song in your pack, make another folder inside of it and put your chart in that folder.

![image](https://i.imgur.com/tizrixd.png)

## Step 2 - Setting Up the Pack/Song.

Go back to the main pack folder you made and make a file called `pack.meta`.

![image](https://i.imgur.com/FL9m2Yt.png)

Open the file in a text editor of your choice, and put in the following code:
```
packName: [Insert your own pack name]
```

There are two optional parameters to your song/pack.

`showName` - Hides the pack name on the pack selection menu.

`banner` - The path to a custom banner that appears on the left side of the screen on the pack selection menu. It is recommended to set `showName` to `false` for this. Make sure it is in the same folder as the pack file.

![image](https://i.imgur.com/wmUWt4R.png)

If you've done it correctly, you should now see your custom pack in the menu.

![image](https://i.imgur.com/K7wX6gr.png)