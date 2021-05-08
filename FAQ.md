# Frequently asked questions

### Players can't join by clicking signs
It may be caused by `spawn-protection` feature from server.properties . Just set it to 0.

### Sheep are invisible when they are carried (only older versions of minecraft - 1.9, 1.10)
It's a spigot bug that wasn't fixed until release 1.11. I had to fix it by myself in the plugin, so it shouldn't appear if your are using spigot. Unfortunately, for some reason my fix isn't working on paper or other spigot forks.