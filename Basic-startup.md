On startup, markov-bot will look around for the `markov-bot.properties` file in the current directory. If it cannot find this file, it will make a sample configuration file and exit. You should review this configuration file, make appropriate changes, and then you can run it again. This basic server configuration contains all of the configurable options, and descriptions of them.

## Basic configuration
In the configuration file, there are `server`s, which are a comma separated list of servers that will be configured. These are just symbolic names and only hold significance in the configuration file. Each server has its own set of parameters, such as the hostname, port, whether it uses SSL, etc. For example:
```INI
servers = freenode,coldfront

freenode.hostname = chat.freenode.net
freenode.nickname = my_markovbot
freenode.channels = #tuug,#my_other_channel
# Save every 30 minutes by default
freenode.save-every = 1800
# Channel-specific options
# This channel is very active, so we save every ten minutes
freenode.#tuug.save-every = 600

# Very basic setup
coldfront.hostname = irc.coldfront.net
coldfront.nickname = cf_markovbot
coldfront.channels = #twitchinstalls
```
As you can see, you can set channel-specific options as well. Refer to the [[configuration reference]] page for more detailed information on configuration options, and [[configuration examples]] for more advanced configuration examples.