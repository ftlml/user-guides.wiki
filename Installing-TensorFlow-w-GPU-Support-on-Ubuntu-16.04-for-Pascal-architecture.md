### Getting Started on Ubuntu 16.04
The instructions in this section will help new developers get their Ubuntu 16.04 environment properly setup.
#### Install CUDA:

**_Install the NVidia 367.35 Driver_**

```
$] sudo add-apt-repository ppa:graphics-drivers/ppa
$] sudo apt-get update
$] sudo apt-get install nvidia-367
```

Then reboot :)

**_Download the CUDA SDK from NVidia_**

Navigate to the [CUDA SDK Download page](https://developer.nvidia.com/cuda-toolkit) and click download under CUDA Tookit 8 RC. Once you login click on Linux -> x86_64 -> Ubuntu -> 16.04 -> runfile (local)

_Make Sure To Download Both The Base Installer And Patch 1_

**_Install the CUDA SDK_**

_Do NOT INSTALL the driver when prompted!_ and _Create a symbolic link to cuda_.

```
$] cd ~/Downloads
$] sudo chmod +x cuda_8.0.27*
$] sudo ./cuda_8.0.27_linux.run --override
$] sudo ./cuda_8.0.27.1_linux.run
$] cd /usr/local/cuda/samples
$] sudo make
$] 1_Utilities/deviceQuery/deviceQuery
$] cd ~
```

**_Install CuDNN_**

Navigate to the [CuDNN Download page](https://developer.nvidia.com/cudnn) and click download. Once you login click on Download cuDNN v5.1 (August 10, 2016), for CUDA 8.0 RC -> cuDNN v5.1 Library for Linux

```
$] cd ~/Downloads
$] tar -xzvf cudnn-8.0-linux-x64-v5.1.tgz
$] sudo cp cuda/include/* /usr/local/cuda/include/
$] sudo cp cuda/lib64/* /usr/local/cuda/lib64
$] sudo ldconfig
```

**_Post Install Configuration_**

Open `~/.bashrc` with your favorite editor and append the following BASH snippet to the end of the file.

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
$] sudo pip install --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow-0.10.0rc0-cp27-none-linux_x86_64.whl
$] python -m tensorflow.models.image.mnist.convolutional
```