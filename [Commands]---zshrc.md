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

**NOTE:** We do not recommend to change the `zsh` script located in `~/zshrc.d/zsh.zsh` because running `zshrc -u` will remove all changes done by the user. Create your own configuration file with `zshrc -c <config_name>` or `zshrc --create-config <config_name>`

## Multi Alias Script

### Table of contents

* [What is it?](#what-is-it)
* [How to configure](#how-to-configure)

### What is it?

A multi alias script will allow you to use an identifier so you can have fast and easy to remember `cd` aliases.

Let's assume that we have the following paths
```
~/ubi/p1
~/ubi/p2
~/ubi/ac1
```
With the aliases you would have to create one alias for each one of these paths and end up with something like this
```
alias p1="cd ~/ubi/p1"
alias p2="cd ~/ubi/p2"
alias ac1="cd ~/ubi/ac1"
```
Meaning that when you type `p1` you would navigate to the folder `~/ubi/p1`.

What if you want the p1 mapped for other folder let's say `~/tut/p1` you would need to create a new alias but you couldn't name it p1, this is where the multi alias script comes in it allows you to create "groups" of aliases.

Taking the previous paths as example now you can have the following commands
```
ubi p1
ubi p2
ubi ac1
tut p1
```
The folders on the same same group does not need to be on the same folder, for example, for the ubi group
```
p1 -> ~/p1
p2 -> ~/other_folder/p2
ac1 -> /wired place to put a documents folder/ac1
```

### How to configure

To setup the multi alias script just type `zshrc --multi-alias` and the setup will be initialized.

1. Give the group name of the multi alias (this would the `ubi` or `tut` in the examples)
2. Give the alias name (this would be the name of the alias for that folder (`p1` is one example)
3. Give the path for that alias (on the `ubi p1` example it would be `~/ubi/p1`)
4. The script will ask you if you `End multi alias script creation? (y/n)` if you type `y` the script will save the multi alias script and reload the configuration if you type `nit will take you back to the step 2

You can see that your multi alias script has been created if you type `zshrc -l` and see the name of the multi alias script in the output