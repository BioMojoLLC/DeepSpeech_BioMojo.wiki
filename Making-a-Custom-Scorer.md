## 1. Setting Up Kenlm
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