## Get the code
First of all clone the repo, making sure you use the recursive flag so you download the submodules too.

    git clone --recursive https://github.com/ParanoidNemo/twolame

Follow the instructions you can find into spam submodule or into spam wiki to install it correctly.

## Installation
After correctly installing S.P.A.M. you have to set up the system in order to use twolame. 

First of all move the twolamerc file you can find into the examples directory into your actual Theme directory or create a new one in it. You could see what the twolame file have to contain in order to work [here](https://github.com/ParanoidNemo/twolame/wiki/The-twolamerc-file)

Then you have to create a twolame directory into your Theme directory

    mkdir ~/.kde4/share/apps/be.shell/Themes/Hydrogen/twolamerc

and you have to copy the .format file into it. Check [here](https://github.com/ParanoidNemo/twolame/wiki/The-.format-files) to have more informations to the .format file.

Last but not least create a fifo directory into ~/.local/share/be.shell/.

    mkdir ~/.local/share/be.shell/fifo

## Usage
To launch twolame you have only to start it from terminal or add it to the autostart menu

    ./twolame.py
