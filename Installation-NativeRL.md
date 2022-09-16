To "install NativeRL", you will need to obtain three files.

1. OpenJDK (I can't find a good public link so contact me if you need a copy)
2. NativeRL (you generated this already in [step 2](https://github.com/PathmindAI/nativerl/wiki/Building-NativeRL))
3. Conda Environment (you generated this already in [step 2](https://github.com/PathmindAI/nativerl/wiki/Building-NativeRL))

Once you obtain these files, place them in a folder and run the commands below.

### Install JDK
`tar xf OpenJDK8U-jdk_x64_linux_hotspot_8u222b10.tar.gz`
`rm -rf OpenJDK8U-jdk_x64_linux_hotspot_8u222b10.tar.gz`

### Build Anaconda Environment (Takes a while)
`mkdir -p conda`
`cd conda`
`tar xf ../rllibpack.tar.gz`
`rm ../rllibpack.tar.gz`
`source bin/activate`
`cd ..`

### Unpack NativeRL
`mkdir -p work`
`cd work`
`unzip ../nativerl-1.8.1-SNAPSHOT-bin.zip`
`rm ../nativerl-1.8.1-SNAPSHOT-bin.zip`
`mv nativerl-bin/* . `
`mv examples/train.sh . `
`cd .. ;`