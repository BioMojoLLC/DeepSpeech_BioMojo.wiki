## 1. Installing Python Virtual Environment
You should use this virtual environment when working with DeepSpeech. This should be done before any of the other steps and you should be in this environment throughout the setup process.
```bash
apt-get update
apt-get install python3-venv
python3 -m venv venv
```
### Connecting to Python Virtual Environment
```bash
source venv/bin/activate
```
Old Way, used in Jacob's container:
```bash
source $HOME/tmp/deepspeech-train-venv/bin/activate
```

### Disconnecting from Python Virtual Environment
```bash
deactivate
```
## 2. Setting Up DeepSpeech
First, cd into /workspace
```bash
git clone --branch v0.9.3 http://github.com/mozilla/DeepSpeech
cd DeepSpeech
pip3 install --upgrade pip==20.2.2 wheel==0.34.2 setuptools==49.6.0
pip3 install --upgrade -e .
pip3 install deepspeech-gpu
cd ..
```
Note: If you get an issue related to issue [#1](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/issues/1) with a "Module not found error: deepspeech_training", then rerun the following command:
```bash
cd Deepspeech
pip3 install --upgrade -e .
```

This will install [this Nvidia maintained version of Tensorflow 1.15.4](https://github.com/NVIDIA/tensorflow#install) that works with CUDA 11 and RTX 30 series graphics cards.
```bash
pip3 install nvidia-pyindex
pip3 install nvidia-tensorflow[horovod]
```
## 4. Getting the DeepSpeech_BioMojo Repository and Git Credentials
This will get the training data you can use with your models.<br>
First, cd into /workspace
```bash
git clone https://github.com/BioMojoLLC/DeepSpeech_BioMojo
git config --global credential.helper cache
git config --global user.email "your.email@biomojo.com"
git config --global user.name "Your Name"
```
## 5. Gdrive Setup
[TODO - Turn This into custom instructions](https://olivermarshall.net/how-to-upload-a-file-to-google-drive-from-the-command-line/)

## 6. TFLite Environment

### Make a new environment
```bash
python -m venv venv-tflite
source venv-tflite/bin/activate
```
### Install the dependencies
When I start running pip commands in the new virtual environment i get an error pictured like the following:![Pip Error](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/blob/main/images/pip_cache_error.PNG)
This issue persists until we run the third command below. The workaround is to use the ```bash --no-cache-dir``` flag with every pip command
```bash
cd DeepSpeech
pip3 install --upgrade pip==20.2.2 wheel==0.34.2 setuptools==49.6.0 --no-cache-dir
pip3 install --upgrade -e . --no-cache-dir
cd ..
pip3 install deepspeech-tflite
```

### Ensure you have the correct TensorFlow version
```bash
pip3 uninstall tensorflow
pip3 install tensorflow==1.15.4
```

### Now export your model
```bash
python3 -u DeepSpeech.py --load_checkpoint_dir path/to/checkpoint --export_tflite --export_dir path/to/export
```