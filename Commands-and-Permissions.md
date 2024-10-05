**You can use `/sq` instead of `/sheepquest` as a main plugin command.**

### Basic permissions
| Permission | Description | Added by default? |
| - | - | - |
| `sheepquest.*` | Gives access to all plugin features. | No |
| `sheepquest.play.*` | Allows to play minigame and use basic commands | Yes |
| `sheepquest.setup.*` | Allows to use game setup commands | No |
| `sheepquest.staff.*` | Allows to moderate game | No |
| `sheepquest.kits.*` | Gives access to all kits | No |
| `sheepquest.vip` | Allows to join vip arenas | No |
| `sheepquest.bypass` | Allows to use blocked commands in arena | No |

### Player commands and permissions (sheepquest.play)
| Command | Description | Permission |
| - | - | - |
| `/sheepquest` | Main plugin command - opens help page | `sheepquest.play.help` |
| `/sq help` | Open help page | `sheepquest.play.help` |
| `/sq join <arena>` | Join specified arena | `sheepquest.play.join` |
| `/sq leave` | Leave current game| `sheepquest.play.leave` |
| `/sq quickjoin` | Join arena which will start the fastest | `sheepquest.play.quickjoin` |
| `/sq stats` | Show your game stats  | `sheepquest.play.stats` |
| `/sq stats <player>` | Show other player's game stats  | `sheepquest.play.stats.others` |
| `/sq statsmenu` | Show your game stats menu | `sheepquest.play.stats.menu` |
| `/sq statsmenu <player>` | Show other player's game stats menu | `sheepquest.play.stats.menu.others` |
| `/sq list` | Show arena list  | `sheepquest.play.list` |
| `/sq arenasmenu` | Open arenas menu  | `sheepquest.play.menu` |
| `-` | Join games by signs  | `sheepquest.play.signs` |

<!---| `/t <message>` | Use in-game chat  | `-` |-->

### Kits permissions (sheepquest.kits)
| Description | Permission | Added by default? |
| - | - | - |
| Standard kit access | `sheepquest.kits.standard` | Yes |
| Archer kit access | `sheepquest.kits.archer` | No |
| Athlete kit access | `sheepquest.kits.athlete` | No |

### Staff commands and permissions (sheepquest.staff)
| Command | Description | Permission |
| - | - | - |
| `/sq staff` | Open staff help page | `sheepquest.staff.help` |
| `/sq forcestart <arena>` | Force arena to start | `sheepquest.staff.start` |
| `/sq forcestop <arena>` | Force arena to stop | `sheepquest.staff.stop` |
| `/sq setactive <arena> <true/false>` | Activate or deactivate arena | `sheepquest.staff.active` |
| `/sq kick <player>` | Kick player from the game | `sheepquest.staff.kick` |
| `/sq staffmenu <arena>` | Open staff menu | `sheepquest.staff.menu` |
| `/sq playersmenu <arena>` | Open players menu | `sheepquest.staff.menu` |

### Arena setup commands and permissions (sheepquest.setup)
| Command | Description | Permission |
| - | - | - |
| `/sq admin` | Open administrator help page | `sheepquest.setup.help` |
| `/sq create <arena>` | Create a new arena | `sheepquest.setup.create` |
| `/sq delete <arena>` | Delete an existing arena | `sheepquest.setup.delete` |
| `/sq setvip <arena> <true/false>` | Set arena as VIP or not | `sheepquest.setup.setvip` |
| `/sq addteam <arena> <team>` | Add team to the arena | `sheepquest.setup.changeteams` |
| `/sq removeteam <arena> <team>` | Remove team from the arena | `sheepquest.setup.changeteams` |
| `/sq listteams <arena>` | Display list of the teams added to the arena | `sheepquest.setup.listteams` |
| `/sq setmainlobby <arena>` | Set main lobby for arena | `sheepquest.setup.setmainlobby` |
| `/sq setwaitingloby <arena>` | Set waiting lobby for arena | `sheepquest.setup.setwaitinglobby` |
| `/sq setminplayers <arena> <count>` | Set minimum players count for arena | `sheepquest.setup.setminplayers` |
| `/sq setmaxplayers <arena> <count>` | Set maximum players count for arena | `sheepquest.setup.setmaxplayers` |
| `/sq setsheepspawn <arena>` | Set sheep spawn point for arena | `sheepquest.setup.setsheepspawn` |
| `/sq setspawn <arena> <team>` | Set teams' spawn points for arena | `sheepquest.setup.setspawn` |
| `/sq wand` | Get setup wand to select teams' areas | `sheepquest.setup.wand` |
| `/sq spawnjoinsheep` | Spawn game join sheep | `sheepquest.setup.joinsheep` |
| `/sq removejoinsheep` | Remove nearby join sheep | `sheepquest.setup.joinsheep` |
| `/sq setteamarea <arena> <team>` | Set teams' areas for arena | `sheepquest.setup.setteamarea` |
| `/sq reload` | Reload all plugin configuration files | `sheepquest.setup.reload` |
| `/sq setupmenu <arena>` | Open setup menu | `sheepquest.setup.menu` |
| `-` | Create or remove game signs | `sheepquest.setup.signs` |

