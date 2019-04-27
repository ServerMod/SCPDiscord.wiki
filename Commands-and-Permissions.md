# Bot commands

## Time

Time is expressed in the format NumberUnit where unit is a unit of time and number is the amount of that time unit, for example 6M represents six months.

Valid time units:

* `s` - Seconds

* `m` - Minutes

* `h` - Hours

* `d` - Days

* `w` - Weeks

* `M` - Months

* `y` - Years

---

### Ban

**Command usage:**

`ban <steamid> <duration> (reason)` - Bans a player from the server.

**Variables:**

* `<steamid>` - The SteamID of the player to be banned.

* `<duration>` - The duration of the ban, time formatting info above.

* `(reason)` - Optional reason for the ban.

Example: `+ban 76561138022363616 4d Bad man.` Bans the player for four days with the reason "Bad man."

---

### Unban

**Command usage:**

`unban <steamid/ip>` - Unbans a player from the server.

**Variables:**

* `<steamid/ip>` - The SteamID or IP of the player to be unbanned.

---

### Kick

**Command usage:**

`kick <steamid> (reason)` - Kicks a player from the server.

**Variables:**

* `<steamid>` - The SteamID of the player to be kicked.
* `(reason)` - Optional reason for the kick.

---

### Kickall

**Command usage:**

`kickall (reason)` - Kicks all players from the server with a message, useful for server shutdowns.

**Variables:**

* `(reason)` - Reason to be displayed to all players kicked.

---

### List

**Command usage:**

`list` - Lists all online players.

---

### Syncrole

**Command usage:**

`syncrole <steamid>` - Syncs your discord role to the game.

**Variables:**

* `<steamid>` - The SteamID of your account.

---
### Unsyncrole

**Command usage:**

`unsyncrole` - Removes the steam account from being synced with your discord account.

---

### Show and hide tag using ToggleTag plugin

**Command usage:**

`hidetag <steamid>` - Hides the tag of a player.

`showtag <steamid>` - Shows the tag of a player.


**Variables:**

* `<steamid>` - The SteamID of the player to change tag of.

---


### Any other console commands

**Command usage:**

Enter the console command starting with your command prefix. Example with command prefix `+`: `+roundrestart`.

---

# Plugin console commands

### Reload

**Command usage:**

`scpd_reload` - Reloads the plugin, all configs and files and reconnects.

---

### Reconnect

**Command usage:**

`scpd_reconnect, scpd_rc` - Reconnects to the bot.

---

### Unsync

**Command usage:**

`scpd_unsync <discordid>` - Manually remove a player from being synced to discord.

**Variables:**

* `<discordid>` - The Discord user ID of the player to be removed.

---

# Permissions

(These only apply when using server commands via remote admin, not through discord)

| Permission | Description |
|--- |--- |
| `scpdiscord.reload` | Allows a player to reload the plugin. |
| `scpdiscord.reconnect` | Allows a player to reconnect the plugin to the bot. |
| `scpdiscord.unsync` | Allows a player to unsync other players from discord. |
| `scpdiscord.verbose`| Allows a player to toggle the verbose setting. |
| `scpdiscord.debug` | Allows a player to toggle the debug setting. |