This page contains a reference of all of the configurable values in the markov-bot configuration.

## Server-specific configuration
This section covers all of the configuration that is for servers only. These options may NOT be used in channel configuration (i.e. `server.#channel.option = ...`)

---
#### `servers`
*Required.* A comma separated list of all of the server listings that will be read by the configuration file. These names are significant to the configuration file only, and are not used in the program beyond config purposes.

**Example:**
```INI
servers = freenode,coldfront
```

---
#### `<server>.hostname`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This determines the hostname to connect to for the given server.

**Example:**
```INI
freenode.hostname = chat.freenode.net
coldfront.hostname = irc.coldfront.net
```

---
#### `<server>.port`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This determines the port to connect on for the given server.

**Example:**
```INI
# SSL IRC port
freenode.port = 6697
```

---
#### `<server>.nickname`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This determines the nickname to use for the given server.

**Example:**
```INI
freenode.nickname = freenode_markovbot
coldfront.nickname = cf_markovbot
```

---
#### `<server>.channels`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This is a comma separated list that tells the bot which channels to join on the server.

**Example:**
```INI
freenode.channels = #tuug,##java,#my_custom_channel
```

---
#### `<server>.ssl`
*Optional. Default: false.* For every server in the [`servers`](#servers) option, this may be filled out as either `true` or `false`. This sets whether to use SSL for this server. Note that the [`port`](#serverport) property may need to be set as well in order to correctly use SSL.

**Example:**
```INI
# SSL IRC port
freenode.port = 6697
freenode.ssl = true
```

---
#### `<server>.password`
*Optional. Default: none.* For every server in the [`servers`](#servers) option, this may be filled out as either `true` or `false`. This sets the password for the given host to be verified by the NickServ. NickServ authentication is currently the only form of authentication, and the bot must already be registered on the network.

**Example:**
```INI
freenode.password = changeme
```

## Channel and server configuration
The following configuration options may be set either server-wide, or channel-wide. Server-wide configuration looks like `server.option = ...`, and channel-wide looks like `server.#channel.option = ...`. Although all of the options in this section will be named after the latter, both server-wide and channel-wide options may be applied.

In addition, all of the following properties are optional. They are not required.

---
#### `<server>.<channel>.save-every`
*Default: 3600*. Determines the number of seconds between every save for markov chains. Must be at least 0.

**Example:**
```INI
# Save every 30 minutes by default on the server
freenode.save-every = 1800
# Except on our channel, where it's pretty quiet and we don't need to save as often
freenode.#tuug.save-every = 3600
```

---
### `<server>.<channel>.save-directory`
*Server default: `chains/<server>`, channel default: `chains/<server>/<channel>`*. The channel name in the path trims any initial octothorpe characters present in the channel name before making its directory.

This option can be very useful if you want to share markov chains among channels or even servers. If the same directory is chosen for multiple channels or servers, users' markov chains will be shared.

**Example:**
```INI
# Set the directory for these markov chains
freenode.channels = ##java,#my_other_room
freenode.##java.save-directory = java-chains
# Everything else will save to chains/freenode/<channel>
```

---
### `<server>.<channel>.random-chance`
*Default: 0.01.* A number between 0.0 and 1.0 (exclusive) to determine how often to generate a random message, every time someone else sends a message in the channel. A chance of 0.01 means that there is a 1/100 chance that a message will be generated every time someone sends a message to that channel. This can also disable random chance messages to be sent by setting its chance to 0.0.

**Example:**
```INI
# This is a crowded, public room; having a random message firing off would be irresponsible, so we disable it.
freenode.##java.random-chance = 0.0
```
