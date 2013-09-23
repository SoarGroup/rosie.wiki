## Navigation  
[Install ABolt](https://github.com/amininger/abolt/wiki/Install-ABolt)  
[Install SBolt](https://github.com/amininger/abolt/wiki/Install-SBolt)  
[Running Bolt](https://github.com/amininger/abolt/wiki/Running-Bolt)  
***

## Environment Variables
Below is a summary of the environment variables used in the process of installation and building. These are customized for my installation so some paths may have slight differences. Most of these are also needed by the programs in order to run. 

    # Added for LCM
    export CLASSPATH=/usr/local/share/java/lcm.jar:./
    
    # Added for April
    export APRIL_HOME=$HOME/apps/april
    export CLASSPATH=$CLASSPATH:$APRIL_HOME/java/april.jar
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$APRIL_HOME/lib:$APRIL_HOME/java/jni/jgl
    alias java='java -ea -server'
    
    # Added for ABolt
    export CLASSPATH=$CLASSPATH:$HOME/abolt/java/abolt.jar
    
    # Added for Soar
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/soar/out/
    export SOAR_HOME=$HOME/soar/out
    
    # Added for LGSoar
    export CLASSPATH=$CLASSPATH:$SOAR_HOME/java/sml.jar:$SOAR_HOME/SoarJavaDebugger.jar
    
    # Added for SBolt
    export CLASSPATH=$CLASSPATH:$HOME/sbolt/language/lgsoar.jar:$HOME/sbolt/sbolt.jar

## Step 1: Running the Kinect
This can be skipped if only using the simulator

First run the setup script (first time only). This will allow you to run the ./kinect program without using sudo. This will require a log-out/log-in to work.

    cd $HOME/abolt/scripts
    sudo sh setup-rules.sh [username]

To start generating Kinect LCM frames run the following:

    cd $HOME/abolt/bin
    ./kinect 2
The number following the ./kinect is the frames per second, to limit it to. I recommend 2 as a default

You will probably have to increase your UDP buffer size to accommodate the large amount of data in the kinect lcm packets. Details can be found [here](http://lcm.googlecode.com/svn-history/r591/www/reference/lcm/multicast.html). In short, add the following code to /etc/sysctl.conf

    net.core.rmem_max=2097152
    net.core.rmem_default=2097152

## Step 2: Kinect Calibration
This can be skipped if only using the simulator. 

    cd $HOME/abolt/config
    cp kinect_calib.config kinect.calib.local (First time only, creates a local copy of the calibration file)
    java abolt.kinect.KinectCalibrator -c kinect.calib.local -a bolt.config
Place the origin, x, and y points as desired to create the mapping to world coordinates. The white box drawn on the screen shows the area that will be clipped, to change this for now manually edit the numbers in the calibration file. (The border points are minX, minY, maxX, maxY). 

## Step 3: Abolt Configuration
Setting up bolt.config only needs to be done once

    cd $HOME/abolt/config
    cp bolt.config.example bolt.config
Edit bolt.config so that the paths are correct for the machine

## Step 4: Setting up the world file
You can pass a world file when you start the visual system. This specifies what simulator objects to create, including all the locations in the scene. You can use some existing world files in bolt.world or empty.world. empty.world is designed to be run with the real world and only has locations. 

Example Block:  

     "abolt.sim.SimBlock"
     {
     X Y Z R P Y     <- The pose information for the block, for now just set R P Y to 0 0 0
     <color>         <- Supports red, orange, yellow, green, blue, purple
     <shape>         <- Supports square, sphere, triangle, t-shape
     <size>          <- Supports small, medium, large
     <weight>        <- Any positive number
     }
Example Location:

    "abolt.sim.SimLocation"
    {
    vec 2
    X Y
    <name>
    ivec 3
    <R> <G> <B>     <- Color of the location, in integer values (0-255)
    <N>             <- Number of state properties
    <property_name>=<value1>,<value2>,...,<valuei>
    ...
    <property_name>=<value1>,<value2>,...,<valuei>
    }
State properties are optional properties on a location that can be set by a soar agent. These are mutually exclusive and the default property value is the first one. For instance, `door=closed,open`

## Step 5: Running ABolt
The java class you want to use is `abolt.bolt.Bolt`. Argument information to Bolt can be seen by using -h. When you run it you need to specify a config file using `-c` (probably bolt.config) and a world file using `-w`. To run in the real world using the kinect and robot arm you also need to use `-k` and `-a`. An optional `-d` will provide some additional debugging windows. 
Examples of running abolt (Assuming inside $HOME/abolt/config):

    java abolt.bolt.Bolt -w bolt.world -c bolt.config            <- Simulator only
    java abolt.bolt.Bolt -w empty.world -c bolt.config -a -k     <- Using the arm and kinect
    java abolt.bolt.Bolt -w empty.world -c bolt.config -a -k -d  <- Shows some additional debugging windows

You can also manually send commands to the arm using abolt.arm.ArmTester

## Step 6: Running SBolt
Create the properties file

    cd $HOME/sbolt/
    cp sbolt.properties.example sbolt.properties
In sbolt.properties are ways to specify how sbolt runs and where it loads productions
To run sbolt:

    cd $HOME/sbolt
    java edu.umich.sbolt.SBolt



    