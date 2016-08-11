### Getting Started on Ubuntu 16.04
The instructions in this section will help new developers get their Ubuntu 16.04 environment properly setup.
#### Install CUDA:

**_Install the NVidia 367.35 Driver_**

```
$] sudo add-apt-repository ppa:graphics-drivers/ppa
$] sudo apt-get update && sudo apt-get install -y nvidia-367
```

**_Download the CUDA SDK from NVidia_**

Navigate to the [CUDA SDK Download page](https://developer.nvidia.com/cuda-toolkit) and click download under CUDA Tookit 8 RC. Once you login click on Linux -> x86_64 -> Ubuntu -> 16.04 -> runfile (local)

**Make sure to download both the Base Installer and Patch 1**

**_Install the CUDA SDK_**

```
$] sudo dpkg -i cuda-repo-ubuntu1404-7-5-local_7.5-18_amd64.deb
$] sudo apt-get install -f
$] sudo apt-get update && sudo apt-get install -y cuda
```

**_Install CuDNN_**

*In order to download CuDNN NVidia requires developers to register*

After you have download the file execute the commands that follow:

```
$] tar -xzvf cudnn-7.0-linux-x64-v4.0-prod.tgz
$] sudo cp cuda/include/* /usr/local/cuda/include/
$] sudo cp cuda/lib64/* /usr/local/cuda/lib64
$] sudo ldconfig
```

**_Post Install Configuration_**

Open `~/.profile` with your favorite editor and append the following BASH snippet to the end of the file.

```bash
# set cuda paths.
if [ -d "/usr/local/cuda" ] ; then
    export CUDA_HOME="/usr/local/cuda"
    export LD_LIBRARY_PATH="$CUDA_HOME/lib64"
    export PATH="$CUDA_HOME/bin:$PATH"
fi
```

**_Install TensorFlow_**
```
$] sudo pip install --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow-0.8.0rc0-cp27-none-linux_x86_64.whl
```