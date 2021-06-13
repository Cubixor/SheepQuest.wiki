### If you encounter any problems during installation or you don't know how to do something contact me on my discord server: http://discord.gg/AQhUVfm
***
# Spigot installation
### If you want to use sheepquest only on one server follow these steps:
1. Put downloaded plugin in your server's plugins folder and start the server.
2. Edit your config file as you want and restart the server or reload the plugin (using `/sq reload` command). If you don't know what each config section is for, the comments (lines started by `#`) will help you (if you don't have them go to [this](https://github.com/Cubixor/SheepQuest/wiki/Config-explanation) page).
3. And you are done! You can start creating your arenas now!


# Bungeecord installation
### If you want to use sheepquest on multiple servers connected by bungeecord follow these steps:
1. Put downloaded plugin in each spigot server's plugin folder and in you bungeecord server's plugin folder.
2. Start your bungeecord server. Communication between servers is based on sockets and if you'd like to change your socket server port (default is `3000`) do it in `bungee-config.yml` file in your bungeecord server's plugin folder and restart the server.
#### Repeat next steps for each spigot server!!!
3. Start spigot server to generate the files, then stop it and go to `/plugins/SheepQuest/` folder.
4. Firstly edit `connection.yml` file: set your server name to be the same as in your bungeecord config.yml, set your bungeecord server's hostname and your socket server port (that you have set in step 2).
5. Then edit `config.yml` file: enter your mysql server details to `database` section, set `bungee-mode` in `bungee` section to `true` and put the name of your lobby server in the `lobby-server` field. Finally you can edit other things in your config.yml
6. And you are done! Now you can start all your servers and start creating arenas!