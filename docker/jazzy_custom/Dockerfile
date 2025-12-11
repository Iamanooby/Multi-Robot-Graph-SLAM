# This Dockerfile is used to build a Docker image with the local state of the Multi-Robot Graph SLAM repository.

FROM ros:jazzy

# Install dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-jazzy-pcl-ros ros-jazzy-pcl-conversions ros-jazzy-nmea-msgs \
    ros-jazzy-tf2 ros-jazzy-tf2-ros ros-jazzy-tf2-sensor-msgs ros-jazzy-tf2-geometry-msgs \
    ros-jazzy-geodesy ros-jazzy-libg2o ros-jazzy-interactive-markers wget \
    libceres-dev ros-jazzy-rmw-zenoh-cpp libgeographiclib-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Set Zenoh as the RMW implementation
ENV RMW_IMPLEMENTATION=rmw_zenoh_cpp

# Set workspace
WORKDIR /home/ubuntu/3d_multi_slam_ws/
SHELL ["/bin/bash", "-c"]
RUN mkdir -p src/NMSS && \
    echo 'source /opt/ros/jazzy/setup.bash' >> /etc/bash.bashrc
    # rosdep update && rosdep install --from-paths src --ignore-src -r -y && \
    # colcon build

    
#install NMSS pre_req
RUN apt update && apt install -y \
    ros-jazzy-pcl-ros \
    ros-jazzy-geodesy \
    ros-jazzy-nmea-msgs \
    && rm -rf /var/lib/apt/lists/*
# COPY ./ ./src
# Build your code



#G2O

# 1) System/build dependencies for g2o
RUN apt-get update && apt-get install -y --no-install-recommends \
    libeigen3-dev \
    libspdlog-dev \
    libsuitesparse-dev \
    qtdeclarative5-dev \
    qt5-qmake \
    libqglviewer-dev-qt5 \
    && rm -rf /var/lib/apt/lists/*

# 2) Clone and build g2o from source
RUN git clone --depth 1 https://github.com/RainerKuemmerle/g2o.git /tmp/g2o && \
    cd /tmp/g2o && \
    mkdir -p build && cd build && \
    cmake .. &&\
    cmake --build . -- -j"$(nproc)" && \
    cmake --install . && \
    ldconfig && \
    cd / && rm -rf /tmp/g2o

# COLCON BUILD
# Optionally set MAKEFLAGS globally for all subsequent builds
ENV MAKEFLAGS="-j8"

# COPY --chown=${USER}:${USER} . src/NMSS

# # Install ROS package dependencies and build workspace
# RUN source /opt/ros/jazzy/setup.sh && \
#     colcon build --symlink-install

RUN echo 'source install/setup.bash' >> /etc/bash.bashrc

#install gdb
RUN apt update && apt install -y \
    gdb \
    && rm -rf /var/lib/apt/lists/*

RUN apt update && apt install -y \
    ros-jazzy-rqt-tf-tree \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y --no-install-recommends \
    libomp-dev \
    python3-scipy \
    python3-progressbar \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install ROS 2 Gazebo integration and Gazebo Harmonic


RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    lsb-release \
    gnupg \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Add Gazebo repository and install Gazebo Harmonic
RUN curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] https://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null && \
    apt-get update && apt-get install -y --no-install-recommends \
    gz-harmonic\
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y \
    ros-jazzy-ros-gz \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install -y \
    ros-jazzy-teleop-twist-keyboard \
    ros-jazzy-teleop-twist-joy \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*  

ENTRYPOINT ["/bin/bash"]
