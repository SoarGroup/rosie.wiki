This wiki gives information on how to get the perceptual/motor system for the Rosie project at the University of Michigan. Installation is targeted towards Ubuntu. Installation is all done from the $HOME directory which you can change as desired. Environment variables should be added to ~/.bashrc

## Navigation  
[Installing Perceptual System](https://github.com/InstructoSoar/rosie/wiki/Installing-Perceptual-System)    
[Installing Rosie](https://github.com/InstructoSoar/rosie/wiki/Installing-Rosie)    
[Running Rosie](https://github.com/InstructoSoar/rosie/wiki/Running-Rosie)
***

# Installation
***
## LCM
The LCM googlecode page and installation instructions can be found [here](http://code.google.com/p/lcm/wiki/BuildInstructions)
### Necessary Packages (LCM and April)
    sudo apt-get install build-essential git-core ant subversion gtk-doc-tools libglib2.0-dev 
    libusb-1.0-0-dev gv libncurses-dev openjdk-6-jdk autopoint libgl1-mesa-dev libpng12-dev

### Installation
    svn checkout http://lcm.googlecode.com/svn/trunk lcm
    cd lcm
    ./bootstrap.sh
    ./configure
    make
    sudo make install
### Environment Variables
`export CLASSPATH=$CLASSPATH:/usr/local/share/java/lcm.jar`
### Testing
If you run the command `lcm-spy` it should launch a window with which you can view LCM messages
***
## April
The april wiki and installation instructions can be found [here](http://april.eecs.umich.edu/wiki/index.php/Download_and_Installation). A summary of the steps are listed below:
### Necessary Packages
(See those for LCM)
### Installation
    git clone git://april.eecs.umich.edu/home/git/april.git
    cd april/java
    ant
### Environment Variables
    export CLASSPATH=$CLASSPATH:$HOME/april/java/april.jar
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/april/lib:$HOME/april/java/jni/jgl
    alias java='java -ea -server'
### Testing
If it all works you should be able to run `java april.vis.VisTest`
***
## libfreenect
OpenKinect installation instructions can be found [here] (http://openkinect.org/wiki/Getting_Started)
### Necessary Packages
    sudo apt-get install git-core cmake libglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev
(If it can't find libglut3-dev then install freeglut3-dev instead)
### Installation
    git clone git://github.com/OpenKinect/libfreenect.git
    cd libfreenect
    mkdir build
    cd build
    cmake ..
    make
    sudo make install
    sudo ldconfig /usr/local/lib64/
### Testing
If the kinect is connected you can view it using `sudo glview`
***
## Rosie Perceptual System
### Installation
    git clone git://umbrella.eecs.umich.edu/mininger/home/probcog2.git probcog
    cd probcog/java
    ant
### Environment Variables
    export CLASSPATH=$CLASSPATH:$HOME/probcog/java/probcog.jar