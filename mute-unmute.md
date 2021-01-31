- [Command](#command)
  * [Description](#description)
  * [Syntax](#syntax)
    + [Example](#example)

# Command
**mute/unmute**

## Description

This command will mute an user giving them a role (configured via `j! config` command) and starting a timer (default period can be configured with the `j! config` command overriden with parametes inline).

The command unmute will rollback the previous mute command and removing the mute role, deleting the timer. If the selected user has not been previously muted the bot will return a message.

## Syntax
`j! mute @user [period (m for minutes, h for hours, d for days)]`

`j! mute @user`

### Example

`j! mute @ivozzo#3046 1d`

`j! unmute @ivozzo#3046 1d`

