# Star-height

## Getting started

### What is it?

Star-height is tool for astronomers made for planning observations. It will show the important data like sidereal time, elevation with included refraction and galactic coordinates. While searching for object it connects to Simbad database and shows the most important data of an object. The coordinates of an object with additional information can be saved for easy search in the future.

### Installation

To install program download from the [latest release](https://github.com/IamNotProgrammer/Star-height/releases) `star-height` and `Data.tar.gz` files. `star-height` is already compiled program for processor x86_64 (so idk if it will work for you) so all you need to do with it is to move it. Go to the directory where files where downloaded and then run these commands

    $ sudo mv ./star-height /usr/local/bin/
    $ tar -xvzf ./Data.tar.gz

Moving binary file to `/usr/local/bin/` will assure that you can run program form any other place in file system. After extracting Data directory it's time to move it to it's position

    $ sudo mv ./Data/ /usr/local/

It's very important to move it to this position otherwise program won't work. Now you can just remove compressed file

    $ rm ./Data.tar.gz

You can enjoy program by running

    $ star-height
    