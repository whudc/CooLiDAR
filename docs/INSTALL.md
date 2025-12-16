# Installation

### General Requirements

This codebase is tested with `torch==2.1.0` and `torchvision==0.16.0`, with `CUDA 11.8` and `gcc 11.4.0`. In order to successfully reproduce the results reported in our paper, we recommend you to follow the exact same configuation with us. However, similar versions that came out lately should be good as well.


### Step 1: Create Enviroment
```Shell
conda create -n coolidar python=3.8
```

### Step 2: Activate Enviroment
```Shell
conda activate coolidar
```

### Step 3: Install PyTorch
```Shell
conda install pytorch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 pytorch-cuda=11.8 -c pytorch -c nvidia
```

### Step 4: Install Necessary Libraries

#### 4.1 - [PyTorch Scatter](https://github.com/rusty1s/pytorch_scatter)
```Shell
conda install pytorch-scatter -c pyg
```

#### 4.2 - [TorchSparse](https://github.com/mit-han-lab/torchsparse)
**Note:** The following steps are **required** in order to use the `voxel` and `fusion` backbones in this codebase.

- Make a directory named `torchsparse_dir`
```Shell
cd package/
mkdir torchsparse_dir/
```

- Unzip the `.zip` files in `package/`
```Shell
unzip sparsehash.zip
unzip torchsparse.zip

mv sparsehash-master/ sparsehash/
```

- Setup `sparsehash` (Note that `${ROOT}` should be your home path to the `PCSeg` folder)
```Shell
cd sparsehash/
./configure --prefix=/${ROOT}/PCSeg/package/torchsparse_dir/sphash/
```
```Shell
make
```
```Shell
make install
```

- Compile `torchsparse`
```Shell
cd ..
pip install ./torchsparse
```

- It takes a while to build wheels. After successfully building `torchsparse`, you should see the following:
```Shell
Successfully built torchsparse
Installing collected packages: torchsparse
Successfully installed torchsparse-1.4.0
```


#### 4.3 - Other Packages
```Shell
pip install pyyaml easydict numba torchpack strictyaml llvmlite easydict scikit-image tqdm SharedArray prettytable opencv-python
```

#### 4.4 - Change PATH in the train.py
Change the PATH in the line 127~132 of the train.py according to your machine.

