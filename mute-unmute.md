- [Command](#command)
  * [Description](#description)
  * [Syntax](#syntax)
    + [Example](#example)

# Command
**mute/unmute**

## Description

This command will mute an user giving them a role (configured via `j! config` command) and starting a timer (default period can be configured with the `j! config` command).

The command unmute will rollback the previous mute command, removing the mute role and deleting the timer. If the selected user has not been previously muted the bot will return a message.

## Syntax
`j! mute @user reason`

`j! unmute @user`

### Example

`j! mute @ivozzo#3046 Ok now you've done it!`

`j! unmute @ivozzo#3046`

