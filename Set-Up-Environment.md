### Install Keras and TensorFlow
--------------------------------
```shell
# Install TensorFlow on NVIDIA Jetson TK1
# Download TF 0.8
wget https://content-na.drive.amazonaws.com/cdproxy/templink/bJzk4fWbRzO3rOvHkjpSKBRvdsc8znCF0n20J1WgfxopX92IB && mv bJzk4fWbRzO3rOvHkjpSKBRvdsc8znCF0n20J1WgfxopX92IB tf8.zip
unzip -d tensorflow tf8.zip && cd tensorflow
sudo pip install tensorflow-0.8.0-py2-none-any.whl

# SciPy, NumPy, OpenCV4Tegra and Depedencies
# http://stackoverflow.com/questions/11114225/installing-scipy-and-numpy-using-pip
sudo apt-get install libblas-dev liblapack-dev libatlas-base-dev gfortran
sudo apt-get install libopencv4tegra-python

# The scipy takes sometime to build and install
sudo pip install -v keras 
```

### Install ROS and Dependencies
--------------------------------
```shell
# http://wiki.ros.org/NvidiaJetsonTK1
```

### Clone Jetson-Car
--------------------
