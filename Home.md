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

You can always use `--help` to see the common arguments or, when given, the command-specific arguments.

## Shortcuts
There is a shortcut for each command, so instead of writing eg. `plunger <target> -C ls -rv` you can simply write `pls <target> -rv`. The name of the shortcut is `p<Command>`.

## Target
The target is an uri that represents the message broker. You can either pass a target directly, or an alias for easier usage in the `.plunger`file (see below).

The direct notation is `provider://[username[:password]@]host[:port][/destination]`

## Common arguments
* -C,--command \<arg>  _/ The command to execute against the target_
* -colors \<arg>  _/ Highlights the output_
* -d,--destination <arg>  _/ Selects the queue or topic, has to start with 'jms.queue.' or 'jms.topic.'_
* -h,--help  _/ Print program usage_
* -v,--verbose  _/ Verbose mode. Causes plunger to print debugging messages about its progress._
* -version  _/ Prints the version_

# .plunger file
plunger makes use of a file `~/.plunger` when available. It is comparable with the ~/.ssh/config file. Targets can be predefined for easier access with aliases. You can asign multiple aliases to a target.

Available properties are `Alias` and `Target`

Simple example:

    Alias local lo
    Target hornetq://username:password@localhost:5445/queue.test

So instead of writing eg. `pls hornetq://username:password@localhost:5445/queue.test` you can simply write `pls local` or `pls lo`. You also can override elements such as the destination, eg. `pls local/queue.other`

# Provider
Plunger is messaging system agnostic, any message broker can be added. To do this, you have to implement the CommandProvider interface as SPI.

## Available provider
* JBoss HornetQ >= 2.2.5 (provider protocol: hornetq)
* Apache ActiveMQ >= 5.8 (provider protocol: amq)

Other provides are planned, take a look at the [issue-list](https://github.com/d8bitr/plunger/issues?state=open).
