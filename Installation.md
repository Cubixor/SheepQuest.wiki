### If you encounter any problems during installation or you don't know how to do something create a ticket on my discord server: http://discord.gg/AQhUVfm
***
# Spigot installation
### If you want to use sheepquest only on one server follow these steps:
1. Put downloaded plugin in your server's plugins folder and start the server.
2. Edit your config file (and optionally messages file) as you want and restart the server or reload the plugin (using `/sq reload` command). If you don't know what each config section is for, the comments (lines started by `#`) will help you (if you don't have them go to [this](https://github.com/Cubixor/SheepQuest/wiki/Config-explanation) page).
3. And you are done! You can start creating your arenas now!


# Bungeecord/Velocity installation
All bungee settings also apply to Velocity. So both bungee-mode and simple-bungee-mode will also work with Velocity. The term "proxy server" in this tutorial refers to Bungeecord or Velocity, depending on what you are using.

There are two ways to use this plugin on multiple spigot servers connected by Bungeecord or Velocity proxy. <br>
1. `bungee-mode` (multiple servers, each with one or more arenas, all arenas available form all servers, additional configuration needed)
2. `simple-bungee-mode` (one server = one arena, no access to the arenas from other servers, easier to set up)

<br>

`bungee-mode` is super powerfull, proprietary sollution for proxy servers, which will make all arenas accessible from each server connected to the proxy. After setting it up, you will be able to access all your arenas and players' stats from all servers, which have the plugin installed, using signs, commands and menus. You can set up your arenas on multiple servers and then access them from your lobby, as if they were on the same server! After joining the arena, you will be sent to the right server and automatically join the selected game.
<br>
`simple-bungee-mode` is a classic bungee mode, which can often be seen in other minigame plugins. Each server can have only one arena and players joining this server automatically join this arena. You cannot use signs, menu or quickjoin command to join this arena from another server (lobby). Arena status is displayed on motd.

### `bungee-mode`


1. Put downloaded plugin in each spigot server's plugin folder and in you proxy server's plugin folder.
2. Start your proxy server. Communication between servers is based on sockets and if you'd like to change your socket server port (default is `3000`) do it in `connection-proxy.yml` file in your proxy server's plugin folder and restart the server.
3. Start spigot server to generate the files, then stop it and go to the `/plugins/SheepQuest/` folder.
4. Firstly edit `connection.yml` file: set your server name to be the same as in your proxy config, set your bungeecord server's hostname and your socket server port (that you have set in step 2). Read the comments in the files carefully!
5. Then edit `config.yml` file: enter your mysql server details to `database` section and set `database-stats` to `true`, set `bungee-mode` in `bungee` section to `true` and put the name of your lobby server in the `lobby-server` field. Finally you can edit other things in your config.yml
6. Repeat steps 3-5 for all your spigot servers
7. And you are done! Now you can start all your servers and start creating arenas!


### `simple-bungee-mode`
1. Install the plugin on all your spigot servers according to the spigot instalation section. DO NOT install the plugin on your proxy server.
2. Enable `simple-bungee-mode` on all your spigot servers. DO NOT enable `bungee-mode`
3. And you are done! After you create an arena on your server, when players join it, they will automatically join the arena. Server will use it's MOTD to display arena state.