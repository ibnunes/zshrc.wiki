## Table of Contents

* [Overview](#overview)
* [Syntax and Options](#syntax-and-options)
* [Multi Alias Script](#multi-alias-script)

## Overview

The `zshrc` command allows you to configure the ZShell and the custom configurations, this command does not work outside the ZShell

## Syntax and Options

The zshrc has the following syntax:

`zshrc option [parameters]`

And contains the following parameters:

| option          | description                                      | parameters                      |
| --------------- | ------------------------------------------------ | ------------------------------- |
| -l              | Lists all the loaded configurations              | _none_                          |
| -c              | Opens the configuration file                     | _(optional)_ configuration file |
| -r              | Reloads the zsh configurations                   | _none_                          |
| -cr             | It's the usage of -c and -r                      | _(optional)_ configuration file |
| -a              | Adds a new alias to the alias configuration file | <alias_name> <alias_command>    |
| --create-config | Creates a new configuration file                 | <configuration_name>            |
| --multi-alias   | Creates a new multi alias script                 | _none_                          |
| -u              | Updates the zsh script                           | _none_                          |
| -h              | Shows the help menu                              | _none_                          |

## Multi Alias Script

### Overview