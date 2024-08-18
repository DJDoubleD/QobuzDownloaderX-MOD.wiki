# Welcome to the QobuzDownloaderX-MOD wiki

This wiki will explain the basic functionality of the QobuzDownloaderX-MOD application.  
_It is a work in progress, screenshots might be added later._

## Logging in

By default, you can login to the app with your normal Qobuz account credentials.
Just like you login to the Qobuz app or website, enter your email and password in the designated textboxes and press the `Login` button.

If you, for some reason, can't log in with your normal credentials, you can click on the `Can't log in? Click here` label under the `Login` button and [login using the alternative way](../wiki/Logging-In-(The-Alternate-Way))

## First time set-up

When launching QobuzDownloaderX-MOD for the first time, you will need to select a download folder where you want to save the downloaded files.  
Just press the `Choose Folder` button and a browser window will open where you can select the base download folder.  
If you want to make use of the build-in Long Paths support (for paths longer then 260 characters), please refer to the [Version 1.2.5.0 Release Notes](https://github.com/DJDoubleD/QobuzDownloaderX-MOD/releases/tag/1.2.5.0) for instructions.

## Downloading items

When you enter the app, you will find a large textbox titled "Qobuz link" at the top of the window (in front of the download button).  
This field is used to enter the links to the items to be downloaded.

The application currently supports downloading `tracks`, `albums`, `artist`, `labels`, `playlists` & `user favorite albums`.  
You can open the item that you want to download in the [Qobuz Webplayer](https://play.qobuz.com/), copy the url and paste it in the app.  
For albums, artists & labels, store links from the [Qobuz webstore](https://www.qobuz.com/us-en/shop) should also work.

Once you entered a valid link, just press the `Download` button to start downloading the requested items.  
When a download is in progress, you can stop the download job by pressing the `Stop Download` button.

### Supported link examples

Your link should look like one of the examples below.

#### Tracks:

````html
https://play.qobuz.com/track/<TrackId>
````

Example: <https://play.qobuz.com/track/193506760>

#### Albums

````html
https://play.qobuz.com/album/<AlbumId>
https://www.qobuz.com/<CountryCode>/album/<AlbumSlug>/<AlbumId>
````

Examples: <https://play.qobuz.com/album/eeoc0adqjm94a>  
<https://www.qobuz.com/us-en/album/im-good-blue-david-guetta-bebe-rexha/eeoc0adqjm94a>

#### Artists

````html
https://play.qobuz.com/artist/<ArtistId>
https://www.qobuz.com/<CountryCode>/interpreter/<slug>/<ArtistId>
````

Examples: <https://play.qobuz.com/artist/686983>  
<https://www.qobuz.com/us-en/interpreter/bebe-rexha/686983>

#### Labels

````html
https://play.qobuz.com/label/<LabelId>
https://www.qobuz.com/<CountryCode>/label/<slug>/download-streaming-albums/<LabelId>
````

Examples: <https://play.qobuz.com/label/49020>  
<https://www.qobuz.com/us-en/label/parlophone-uk/download-streaming-albums/49020>

#### Playlists

````html
https://play.qobuz.com/playlist/<PlaylistId>
````

#### User Favorite Albums

````html
https://play.qobuz.com/user/library/favorites/albums
````

#### User Favorite Artists

````html
https://play.qobuz.com/user/library/favorites/artists
````

#### User Favorite Tracks

````html
https://play.qobuz.com/user/library/favorites/tracks
````

## Integrated search

QobuzDownloaderX-MOD offers an integrated search function so you don't have to leave the app to find and download what you want.
To open the search form, just press the `Open Search` button.
You can search for albums (default selected) or tracks.
Just enter your search query in the searchfield and press the `Search` button.
QobuzDownloaderX-MOD will return maximum 15 relevant results directly from the Qobuz service.
Only the results available in the region of your user will be returned.

![image](https://user-images.githubusercontent.com/34967020/232247962-f6a89535-fbb7-4117-a919-a4d68485ebee.png)

You can use the links in the result rows to preview the items in either the Qobuz web player or store (if available).
Clicking the `Download` button in a result row will automatically start the download and close the search form.