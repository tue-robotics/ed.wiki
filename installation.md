# Installation

## Requirements

* Ubuntu (12.04 or newer)
* ROS (Hydro or newer)
* TF-graph: transforms must be available from the robots' odometry frame to the sensor frames

## Installation

We assume you have successfully installed ROS and set-up a Catkin workspace. Check out the following packages in your workspace:

    cd <your_catkin_workspace>/src

    git clone https://github.com/tue-robotics/ed.git
    git clone https://github.com/tue-robotics/tue_filesystem
    git clone https://github.com/tue-robotics/geolib2
    git clone https://github.com/tue-robotics/code_profiler
    git clone https://github.com/tue-robotics/tue_config.git
    git clone https://github.com/tue-robotics/ed_object_models.git
    git clone https://github.com/tue-robotics/tue_serialization
    git clone https://github.com/tue-robotics/rgbd
    git clone https://github.com/tue-robotics/ed_gui_server.git
    
You will also need the following system dependencies:

    sudo apt-get install ros-hydro-visualization-msgs ros-hydro-geometry-msgs ros-hydro-pcl-ros ros-hydro-message-filters ros-hydro-image-geometry ros-hydro-kdl-parser libyaml-dev ros-hydro-roslib ros-hydro-navigation ros-hydro-std-srvs ros-hydro-cv-bridge ros-hydro-tf libassimp-dev ros-hydro-message-generation ros-hydro-roscpp ros-hydro-message-runtime ros-hydro-class-loader ros-hydro-pcl-conversions
    
This should be sufficient to successfully compile ED:

    cd <your_catkin_workspace>
    catkin_make