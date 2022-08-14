HTML Designer has the ability to interface with your Spotify playback from within the IDE, with three limitations :

 - *You must have spotify premium*
 - *You must have a spotify client to listen through*
 - *You must set up your own API keys*

As the project is open source, we will not ship any API keys with the IDE for security reasons (any person who finds a Spotify secret may abuse your spotify API application). Therefore you'll have to create your own API keys.

# Authenticating with Spotify
> **Remember, this will only work on paid premium accounts.**

## Step 1 : Create your own spotify keys.

 - Navigate to [developer.spotify.com](https://developer.spotify.com/dashboard/).
 - Sign up if you haven't already, and open the dashboard.

![Screen Shot 2022-08-13 at 17 40 27](https://user-images.githubusercontent.com/50697488/184503079-18eca128-22f5-46e2-963f-584010d12028.png)

 - Click 'Create an app'.
 - Name it 'HTML Designer'
 - Provide some text in the description. Doesn't matter what.
 - Read and agree with the ToS.
 - Click 'create'

### Configuring the callback

Later on, you'll receive an authorisation code. Spotify needs to know where to send it.

 - Click 'Edit Settings'

![Screen Shot 2022-08-14 at 18 57 36](https://user-images.githubusercontent.com/50697488/184549014-548d6afa-cc49-4ea8-b77b-64fdb48acdc6.png)

 - Copy and paste `https://jordantgray.uk/SplashX6/spotify-callback` into the 'Redirect URL' section
 - Click 'add'

![Screen Shot 2022-08-13 at 19 28 07](https://user-images.githubusercontent.com/50697488/184506470-41c0bac9-a61f-4540-a7ae-8d77de4a8225.png)


 - Click 'save'

### Obtain the keys

 - Locate the 'Client ID'
 - Click 'show Client Secret'


![Screen Shot 2022-08-13 at 17 43 43](https://user-images.githubusercontent.com/50697488/184503258-b071f4ec-6eb7-49c2-82db-3fbe3ec7dca5.png)

> Note : the keys shown in this image are no longer valid.


These two pieces of text are your keys. **Don't share them with anyone.**

## Step 2 : Entering your keys.

 - On the IDE's menu, click `Spotify > connect`

![Screen Shot 2022-08-13 at 17 48 04](https://user-images.githubusercontent.com/50697488/184503340-21457c7c-5527-4945-8edf-d57b7140d80e.png)

 - When prompted, copy and paste your ID and secret.

![Screen Shot 2022-08-14 at 18 56 46](https://user-images.githubusercontent.com/50697488/184548998-fe89fd76-ebbd-4d9c-8b5b-1af62cae6e15.png)

## Step 3 : Consent & Authentication

Now that the IDE has the keys, it will request permission from Spotify to access your information.

*Spotify will confirm this with you first.*

 - After entering your spotify details, the IDE should have opened a browser.

Spotify is now telling you what data the IDE will be able to access, and asking if you're okay to with it.

![Screen Shot 2022-08-13 at 17 59 41](https://user-images.githubusercontent.com/50697488/184503753-20ebb9e2-76bf-4f29-8f0b-0dec0769cb05.png)

 - Read what information can be accessed, and consent.
 - Copy the code that appears in your browser.

> Note that the page that displays the code was made for my game, Splash X6. Until i can be bothered to make a duplicate for this project, it will say `Spotify for Splash X6`. *This is okay.*

 - Paste the code into HTML Designer. **Be sure to copy it wholly.**

## Done!

Now that the IDE has the authentication code, it will spend a few seconds retrieving information about your library and will be ready to use.

# Usage

Spotify **Cannot be played within the IDE**.

Spotify only allows us to control your listening session in any spotify client.

This may be on your computer, phone, Google Home, or on the other side of the world. As long as spotify is playing somewhere, on a device that has access to the internet, the IDE can control it.

### Create an active session to control

 - Open Spotify on the device you want to listen with.
 - Play something.

> If the IDE cannot locate an active session. Try restarting spotify.

After the IDE has located an active session, the onscreen controls can be used to manipulate it.

> TODO this section needs to be improved when the GUI in the editor is also improved.

# Your data.

We don't want to know anything personal about you, so we try to store as little as possible.

We *do* cache in RAM :
> (whilst connected to a session)
 - Your liked albums
 - Your liked Playlists
 - Your liked artists

We *do* store on disk :
> (in the config registry, `~/.HTMLDesigner/config.registry`)
 - Your app's secret
 - Your app's ID
 - Access token (Used to authenticate requests to spotify. Expires after an hour.)
 - Refresh token (Used hourly to refresh the connection to spotify.)
 - The authentication code (The code you provided to confirm your consent.)

This information is **only** used to connect, display to **you**, and control your playback.

We honestly don't care about what artists you follow. We never share it with anyone, and it stays on your computer.