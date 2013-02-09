Plunger is a simple messaging client for the shell. It will closely follow the principles of *nix programs that allow chaining by piping output from one program to another. The output should be readable by humans, textual, but also usable for further processing.

# Available commands
* [[ls|Command ls]] - lists the available destinations
* cat - consumes/reads messages
* put - sends messages to a destination
* count - shows the number of messages/consumers for a destination

# Provider
Plunger is messaging system agnostic, any message broker can be added. To do this, you have to implement the CommandProvider interface as SPI.

## Available provider
* HornetQ 2.2.x (hornet

## Planned provider
* ActiveMQ
* STOMP
* AMQP
* Mail POP
* Mail IMAP

# Requirements
* Java 7
