In order to properly use our plugin, you need to perform some initial configuration steps. This wiki will guide you through everything you need to do.
# What is DiscordVC?
DiscordVC is a plugin allowing players to use proximity voice chat without installing any modifications for Minecraft. It's the simplest possible solution for small groups of players wanting to enhance their Minecraft gameplay. 
## So how does it work?
DiscordVC heavily relies on *[BetterDiscord](https://betterdiscord.app/)* plugin manager to provide cross-user voice attenuation. This means that for DiscordVC to work, every player who wants to take advantage of this plugin has to have installed the BetterDiscord plugin manager and load our Discord plugin into it. 

### In detail
DiscordVC Minecraft plugin gathers all player's positions and creates *a distance matrix* consisting of relative distances between any pair of players on the server. Gathered data is then converted to volume data between players. Now, for end-users to take advantage of this data, Bukkit plugin provides a WebSocket server endpoint, that's why it's required to forward an additional port for DiscordVC to work. Now, when a discord user joins Minecraft voice chat channel (configured by the server admin), our Discord plugin opens a new socket connection to the Bukkit server socket providing the user's Discord ID. Next, Minecraft plugin look-ups the discord link user table and looks for entry containing provided Discord ID. Depending on the result of this operation socket connection is closed and rejected, or Minecraft server starts sending volume lists relative to the given user.

# Prerequisites
To use our plugin you first need to:
* Bukkit-based server engine on your Minecraft server
* Minimal experience in editing *.yml* files
* Be able to forward additional ports besides default Minecraft ports

Any player on the server willing to use DiscordVC:
* Must install [BetterDiscord](https://betterdiscord.app/) plugin manager
* Load our custom Discord plugin to *BetterDiscord*

# Configuring the Minecraft plugin
As with any other Bukkit plugin, first, you need to download the *.jar* file and place it into your *plugins* folder. After running the server for the first time with the plugin loaded, config file should be generated. It will look something like this:
```yml
maxHearDistance: 100           # Max hearing distance in blocks
noAttenuationDistance: 10      # Max distance up to there is no voice attenuation
webSocketPort: 8080            # Socket server port (we will talk about it later)
links:                         # Discord ID - Minecraft UID link list (that also will be explained later in this tutorial)
  00000000-0000-0000-0000-000000000000: 0
```
## Configuring WebSocket port
As mentioned [here](https://github.com/smachay/minecraft-proximity-voice-chat/wiki#in-detail), Minecraft plugin provides volume data for all discord users through the WebSocket server. This means that a crucial step in configuring the DiscordVC plugin is preparing your environment for running the WebSocket server, more specifically **port forwarding**.
## Adding discord links
There are two ways of configuring our plugin: using our own Discord link system or Discord SRV. Our implementation is a lot simpler and faster in configuration, however, Discord SRV solution is a lot more flexible and user-friendly. Also please keep in mind that if you choose our implementation you will need to manually add every player to the config file whereas in Discord SRV every player can link their accounts on their own.

### Player links configuration using the plugins link system
**Be aware that if you decide to use this option, you will need to add every player manually to the config file. This means that if a new player joins your server, YOU will need to add his credentials manually to the config file in order for this player to use proximity voice chat.**

To add a new player link to the config you will need 2 pieces of information about this player:
* Player's Minecraft Universal Unique ID (UUID). You can convert the player's nickname to UUID [here](https://mcuuid.net/) (as long as you are using an online-mode server).
* Player's Discord ID, which you can get following [this](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID) tutorial.

Now, that you have all the required information you can begin editing the config file.
Similarly to the template data provided for you in the config file, in the links section of your *config.yml* file, put the player's UUID following Discord ID.
Please make sure that this data is formatted correctly (exactly as template data, including digits length and all dashes).

### Player links configuration using Discord SRV
To configure player links with Discord SRV please refer to Discord SRV [tutorial](https://docs.discordsrv.com/Installation/) explaining every step in the configuration process. After that, there is not much needed to be done on our plugin's side. MinecraftVC will automatically detect DiscordSRV and connect to its API to acquire existing player links. This method is a lot faster if you've been already using DiscordSRV prior to installing this plugin. 

## SSL certificates
Unfortunately, due to some restrictions, all communication between Minecraft plugin and Discord must be carried out via a secured network socket. That form of communication requires some form of a certificate. There are 2 ways of acquiring such a certificate - buying one from a verified authority or **generating a self-signed certificate on your own**. We will focus on the second case for obvious reasons. Fortunately, our plugin automatically generates such a certificate when none is found, all you have to do is perform some simple configuration **before the first run of the plugin**. If you already ran the server prior to performing the initial configuration then, all you have to do is remove *keystore* file from the server root directory. This file stores all certificate and private key information generated by the plugin.

### Generating SSL certificate
For a valid certificate to be generated by the plugin, DNS names/IP addresses of the server must be provided. To do that, simply go to *config.yml* and in * serverIPAddresses* section simply list every possible DNS name or IP address used by your server, that's all! Now, you can run the server, so the plugin can generate the certificate for you. You will see a big message in your terminal saying that a new certificate was generated.

### Distributing SSL certificates
Unfortunately, that's not all you have to do, to make it all work. The last step is to distribute your certificate. In your server root directory, you will see *.crt* file. That's your generated certificate, but as you probably remember it was generated by us, meaning it is self-signed. That means that there's no authority that could verify the authenticity of this certificate, meaning other users that will try to connect to secured resources your server provides, will not be able. So, how can we fix it? All users, willing to connect to those resources, must trust your certificate (install it in their operating system).

To install the certificate, first, send generated *.crt* file to your friend and tell him to follow one of the guides listed below:
- For [Windows](https://techcommunity.microsoft.com/t5/windows-server-essentials-and/installing-a-self-signed-certificate-as-a-trusted-root-ca-in/ba-p/396105)
- For:
    1. Locate where your certificate file is. It is likely to be somewhere near your web server configurations.
    2. Open up Keychain Access. You can get to it from Application/Utilities/Keychain Access.app.
    3. Drag your certificate into Keychain Access.
    4. Go into the Certificates section and locate the certificate you just added
    5. Double click on it, enter the trust section and under “When using this certificate” select “Always Trust”



# Configuring BetterDiscord plugin
Now, that you have configured all major functions in our Bukkit plugin, its time to take care of Discord side.
## What is BetterDiscord?
BetterDiscord is a plugin manager for Discord. Just like in Minecraft, in order to install plugins, you have to install Bukkit, in Discord you can do the same with help of BetterDiscord.
## 