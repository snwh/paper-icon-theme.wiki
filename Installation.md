# Installing Paper

There are several ways to install the Paper icon theme on your system

### Building from source

You can build and install the Paper icon theme from source:

    ./autogen.sh
    make
    sudo make install

This method will require you to have ```gnome-common``` package on your system

### Using the provided installation script

Alternatively you may install Paper with the provided installation script:

    ./install-icon-theme.sh

### From a Launchpad PPA

For Ubuntu & related distributions, you can install Paper from a Launchpad PPA

    sudo add-apt-repository ppa:snwh/pulp
    sudo apt-get update && sudo apt-get install paper-icon-theme