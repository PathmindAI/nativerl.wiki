## Required Software
* A Linux distribution. I'm currently using Rocky Linux which works fine.
* A Docker environment if you don’t have a Linux machine.

## Commands

Assuming that you are building NativeRL via Docker, follow the commands below.

### Create Docker Image
`docker pull rockylinux`

### Mount NativeRL 
`docker run -v /User/usename/Documents/Github/nativerl:/nativerl -it rockylinux:latest`

### Install Dependencies
`yum install sudo -y`
`sudo yum install cmake3`
`sudo yum install make`

### Install Anaconda
`wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh`
`bash Anaconda3-2019.03-Linux-x86_64.sh`
`conda install -c conda-forge conda-pack`

### Install Python Libraries
`pip install ray[rllib]==1.3.0`
`pip install tensorflow`
`pip install fire`

### Build NativeRL

Run the command below and pluck out "nativerl-1.8.1-SNAPSHOT-bin.zip" from the "target" folder (from "nativerl" folder).

`mvn clean install -Djavacpp.platform.custom -Djavacpp.platform.linux-x86_64 -Djavacpp.platform.macosx-x86_64 -Djavacpp.platform.windows-x86_64`

### Build Conda Environment

This will generate a file called "rllibpack.tar.gz". Pluck out this file too as you will need it later.

`conda pack -o rllibpack.tar.gz`

### Save Docker Image For Future Use
`docker commit [container_id] rockylinux:latest`