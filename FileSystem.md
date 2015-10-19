## Filesystem
The file system applet show the current status of the file system. It creates a fifo file into ~/.local/share/be.shell/fifo/ directory.

## Setting up the twolamerc section
First of all open the twolamerc file and check if the filesystem thread is active (start_fs = 1) under the twolame section; then move to the fs section.
Here you can choose up to 5 different mount points you would info will be showned (leave the ones you doesn't use commented). Remember to update the mnt_num accordingly.

## Modify the format file
Copy or create a fs.format file into your BE::Shell Theme directory, under a subdir called 'twolame' and modify it as you like. You could see a example of a fs.format file into the examples directory in this repo.

## Create the be.shell entry
Add to the be.shell file the filesystem entry and add it to a Panel to visualize it.

    [email]
    FiFo=/home/nemo/.local/share/be.shell/fifo/twolame_mail
    Lines=1
    Type=Label