This page contains a reference of all of the configurable values in the markov-bot configuration.

#### `servers`
*Required.* A comma separated list of all of the server listings that will be read by the configuration file. These names are significant to the configuration file only, and are not used in the program beyond config purposes.

**Example:**
```INI
servers = freenode,coldfront
```

---
#### `<servername>.hostname`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This determines the hostname to connect to for the given server.

**Example:**
```INI
freenode.hostname = chat.freenode.net
coldfront.hostname = irc.coldfront.net
```

---
#### `<servername>.port`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This determines the port to connect on for the given server.

**Example:**
```INI
# SSL IRC port
freenode.port = 6697
```

---
#### `<servername>.nickname`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This determines the nickname to use for the given server.

**Example:**
```INI
freenode.nickname = freenode_markovbot
coldfront.nickname = cf_markovbot
```

---
#### `<servername>.channels`
*Required.* For every server in the [`servers`](#servers) option, there must exist at least one of these for the appropriate server. This is a comma separated list that tells the bot which channels to join on the server.

**Example:**
```INI
freenode.channels = #tuug,##java,#my_custom_channel
```

---
#### `<servername>.ssl`
*Optional. Default: false.* For every server in the [`servers`](#servers) option, this may be filled out as either `true` or `false`. This sets whether to use SSL for this server. Note that the [`port`](#servernameport) property may need to be set as well in order to correctly use SSL.

**Example:**
```INI
# SSL IRC port
freenode.port = 6697
freenode.ssl = true
```

---
#### `<servername>.password`
*Optional. Default: none.* For every server in the [`servers`](#servers) option, this may be filled out as either `true` or `false`. This sets the password for the given host to be verified by the NickServ. NickServ authentication is currently the only form of authentication, and the bot must already be registered on the network.

**Example:**
```INI
freenode.password = changeme
```
