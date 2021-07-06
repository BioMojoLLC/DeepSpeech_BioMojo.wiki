### Overview
This quick guide shows how to set up your windows commmand prompt for running DeepSpeech in real time. The assumption is that you have the following already:
* python
* pip
* A folder for DeepSpeech work in your system (Including a cloned DeepSpeech repository folder)

### Set up Virtual Environment

Install virtualenv
```bash
pip install virtualenv
```

Create a folder to hold the environment 
```bash
python3 -m venv venv
```
Activate the environment
```bash 
venv\Scripts\activate
```
deactivate the environment
```bash
deactivate
```

### Get mic_vad_streaming
In the [DeepSpeech_Examples](https://github.com/mozilla/DeepSpeech-examples) repository, there is a subdirectory - [mic_vad_streaming](https://github.com/mozilla/DeepSpeech-examples/tree/r0.9/mic_vad_streaming). This directory contains everything we need for real time transcription using DeepSpeech. You can download the directory through [DownGit](https://downgit.github.io/#/home) using the mic_vad_streaming link. Unzip the downloaded folder and save it into your local DeepSpeech directory. 

### Download the requirements
Before you can install the requirements, you need to to get and setup the portaudio binaries. These are a slight modification of the instructions found [here](https://github.com/spatialaudio/portaudio-binaries).

```bash
git clone https://github.com/mxe/mxe.git
cd mxe
git fetch origin pull/2631/head:pa-19.7.0
git checkout pa-19.7.0
cd ..
wget http://www.steinberg.net/sdk_downloads/asiosdk2.3.zip
SET PATH=$(pwd)"/mxe/usr/bin:$PATH"
```

\Open the file mxe/src/portaudio.mk and change --with-winapi=wmme,directx,wdmks,wasapi to --with-winapi=wmme,directx,wdmks,wasapi,asio (and make sure to keep the backslash at the end of the line). To the first line starting with "$(MAKE)", append " EXAMPLES= SELFTESTS=" (without the quotes). Delete the 4 lines before the last line (i.e. keep the line with "endef"). After saving your changes, please continue:


```cd``` into your mic_vad_streaming folder, install the requirements
```bash
pip install -r requirements.txt
```