```
# nnpack
cd ~/repo
sudo apt-get install ninja-build || brew install ninja
sudo pip3 install --upgrade git+https://github.com/Maratyszcza/PeachPy
sudo pip3 install --upgrade git+https://github.com/Maratyszcza/confu
git clone https://github.com/Maratyszcza/NNPACK.git
cd NNPACK
$ git reset --hard 9c6747d7b80051b40e6f92d6828e2ed997529cd2
$ git submodule init && git submodule update --recursive
$ python ./configure.py --enable-shared
$ ninja
$ cd ~
confu setup
python3 ./configure.py
ninja

#Set lib path of NNPACK as the environment variable, e.g. export #LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$YOUR_NNPACK_INSTALL_PATH/lib
#Add the include file of NNPACK and its third-party to ADD_CFLAGS in config.mk, e.g. ADD_CFLAGS = -#I$(YOUR_NNPACK_INSTALL_PATH)/include/ -I$(YOUR_NNPACK_INSTALL_PATH)/third-party/pthreadpool/include/
#Set USE_NNPACK = 1 in config.mk.

sudo apt-get install -y build-essential git
sudo apt-get install -y libopenblas-dev
sudo apt-get install -y libopencv-dev
git clone --recursive https://github.com/apache/incubator-mxnet.git mxnet --branch 0.11.0
cd mxnet
# 
make -j $(nproc) USE_OPENCV=1 USE_BLAS=openblas USE_CUDA=1 USE_CUDA_PATH=/usr/local/cuda USE_CUDNN=1
sudo apt-get install -y python-pip
sudo pip3 install graphviz
sudo pip3 install Jupyter
```