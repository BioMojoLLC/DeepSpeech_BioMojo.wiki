## 1. Installing Python
```bash
apt-get update
apt-get install python3
```
## 2. Installing Python Virtual Environment
You should use this virtual environment when working with DeepSpeech. This should be done before any of the other steps and you should be in this environment throughout the setup process.
```bash
apt-get install python3-venv
python3 -m venv $HOME/tmp/deepspeech-train-venv
```
### Connecting to Python Virtual Environment
```bash
source $HOME/tmp/deepspeech-train-venv/bin/activate
```
### Disconnecting from Python Virtual Environment
```bash
deactivate
```
## 3. Setting up Pip
```bash
pip3 install --upgrade pip==20.2.2 wheel==0.34.2 setuptools==49.6.0
```
## 4. Installing Git
```bash
apt install git-all
```
## 5. Setting Up DeepSpeech
First, cd into /workspace
```bash
git clone --branch v0.9.3 http://github.com/mozilla/DeepSpeech
pip3 install deepspeech
pip3 install deepspeech-gpu
```
## 6. Tensorflow
This will install [this Nvidia maintained version of Tensorflow 1.15.4](https://github.com/NVIDIA/tensorflow#install) that works with CUDA 11 and RTX 30 series graphics cards.
```bash
pip3 install nvidia-pyindex
pip3 install nvidia-tensorflow[horovod]
```
## 7. Setting Up Kenlm
DeepSpeech has a version of kenlm included with it, however it does not have all of the functionality we need. This will install the full build of kenlm.<br>
First, cd into /workspace
```bash
git clone https://github.com/kpu/kenlm
cd kenlm
mkdir -p build
apt update
apt install -y cmake
apt install build-essential libboost-system-dev libboost-thread-dev libboost-program-options-dev libboost-test-dev libeigen3-dev zlib1g-dev libbz2-dev liblzma-dev
cd build
cmake ..
make -j 4
```
## 8. Setting up the DeepSpeech_BioMojo Repository and Git Credentials
This will get the training data you can use with your models.<br>
First, cd into /workspace
```bash
git clone https://github.com/BioMojoLLC/DeepSpeech_BioMojo
git config --global credential.helper cache
git config --global user.email "your.email@biomojo.com"
git config --global user.name "Your Name"
```