## Requirements

1. ZShell (http://zsh.sourceforge.net/ )

## Downloading and Installing (recommended method)

To install the scripts without cloning just enter the following command into the ZShell

`zsh -c "$(curl -fsSL https://raw.githubusercontent.com/thoga31/zshrc/master/setup.zsh)"`

## Alternative download method (using curl)

1. Navigate to a folder of your choosing (recommend the download folder)
2. Run the command `curl https://raw.githubusercontent.com/thoga31/zshrc/master/setup.zsh -o setup.zsh`
3. Run the setup `zsh setup.zsh`
4. Follow the instructions

## Alternative download method (download from the releases page)

1. Get the script from the [releases](https://github.com/thoga31/zshrc/releases/tag/1.0.0) page
2. Open the terminal and navigate to the folder where you downloaded the script
3. Run the command `zsh setup.zsh`

**NOTE:** Running the script like `./setup.zsh` will not work properly


## Installation Process

1. You may delete your .zshrc completely and replace it with this one if you choose to only update type `n` and it will append the necessary configuration to the file
2. You may install a custom compilation process, check the file in the folder zshrc.d/cc.zsh 
3. You may install a compilation of OpenGL with gcc, check the file in the folder zshrd.d/gl.zsh
4. You may install a package manager aliases, check the file in the folder zshrd.d/up.zsh
5. You may create one or more multi alias script

A multi alias script allows you to use a command like `ubi tc` or `ubi tm`

If you decide to create a multi alias script you must 
1. Give an multi alias name like `ubi` or `repos` or other name of your choosing
2. The script will ask for an alias name and path for instance `tc` for alias and `~/ubi/tc` for the path if the path contains spaces enter the path like this `~/ubi/teoria\ da\ computação`
3. After entering the Alias and Path you can type `n` if you want to add more aliases to the same multi alias script.
4. After entering all the aliases to the script and typing `y` you will be asked if you want to add a new multi alias script, if you type `y` it will take through the above steps again, if you type `n` it will finish the installation

**NOTE:** You don't need to download any adicional files mentioned in the installation process