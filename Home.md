Plunger is a simple messaging client for the shell. It will closely follow the principles of *nix programs that allow chaining by piping output from one program to another. The output should be readable by humans, textual, but also usable for further processing.

It is written in Java 7, and provides convenience scripts for bash.

# Available commands
* [[ls|Command ls]] - lists the available destinations
* [[cat|Command cat]] - consumes/reads messages
* [[put|Command put]] - sends messages to a destination
* [[count|Command count]] - shows the number of messages/consumers for a destination

# Usage
Basic usage is:
`plunger <target> [options]`

**(!)** There are shortcuts for the commands, so instead of writing eg. `plunger target -C ls -rv` you can simply write `pls target -rv`. The name of the shortcut is `p<Command>`.

## Target
The target is an uri that represents the message broker. You can either pass a target directly, or an alias for easier usage in the `.plunger`file (see below).

The direct notation is `provider://[username[:password]@]host[:port]`

# .plunger file
plunger makes use of a file `~/.plunger` when available. It is comparable with the ~/.ssh/config file. Targets used can be predefine for easier access.

Available properties are: Host, Hostname, Port, Username, Password, Destination (May change soon)

## Common arguments
* -C,--command \<arg>  _/ The command to execute against the target_
* -colors \<arg>  _/ Highlights the output_
* -d,--destination <arg>  _/ Selects the queue or topic, has to start with 'jms.queue.' or 'jms.topic.'_
* -h,--help  _/ Print program usage_
* -v,--verbose  _/ Verbose mode. Causes plunger to print debugging messages about its progress._
* -version  _/ Prints the version_

# Provider
Plunger is messaging system agnostic, any message broker can be added. To do this, you have to implement the CommandProvider interface as SPI.

## Available provider
* HornetQ 2.2.x (hornetq-2.2)

## Planned provider
* ActiveMQ
* STOMP
* AMQP
* Mail POP
* Mail IMAP

# Requirements
* Java 7
