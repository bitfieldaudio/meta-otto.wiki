Devtool is useful for making modifications to some code, cross compiling, then deploying to the target to test without having to recompile the image. Here's how you'd normally use it for something like otto-core:

1. First make sure your bitbake environment is set up and you are in your build folder (see otto-bsp-platform first if you do not know what this means):
```
source setup-environment build
```

2. Create a local source directory of the recipe you want to modify.
```
devtool modify otto-core
```

3. Modify the source in build/workspace/sources/otto-core

4. Build the source
```
devtool build otto-core
```
5. Make sure your target system is on and connected to the internet. See the [Connecting to WiFi](https://github.com/adorbs/meta-otto/wiki/Connecting-to-WIFI) page for more information. You can get the IP address by running
```
hostname -i
```
from the target.

6. Deploy the application to the target
```
devtool deploy-target -s otto-core root@<ip_address>
``` 