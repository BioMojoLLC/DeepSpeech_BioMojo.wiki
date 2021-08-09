# Overview
This quick guide that explains how to set up your Windows Command Prompt for running DeepSpeech in real time. 

You need the following:
* python version **3.6** (3.7+ will not work)
* A working computer microphone
* A folder for DeepSpeech work in your system 
* Basic knowledge of commands to navigate within the Windows Command Prompt

## 1. Set up Virtual Environment
Start the windows command prompt as **Administrator**

Install virtualenv
```bash
pip install virtualenv
```

Create a folder to hold the environment 
```bash
python3 -m venv venv
```
Activate the environment

Notice, windows command prompt uses '\' instead of '/' as on Linux. 
```bash 
venv\Scripts\activate
```
deactivate the environment
```bash
deactivate
```

##  2. Get mic_vad_streaming
In the [DeepSpeech_Examples](https://github.com/mozilla/DeepSpeech-examples) repository, there is a subdirectory - [mic_vad_streaming](https://github.com/mozilla/DeepSpeech-examples/tree/r0.9/mic_vad_streaming). This directory contains everything we need for real time transcription using DeepSpeech. You can download the directory through [DownGit](https://downgit.github.io/#/home) using the mic_vad_streaming link. Unzip the downloaded folder and save it into your local DeepSpeech directory. 

## 3. Download the requirements
```cd``` into your mic_vad_streaming folder, install the requirements
```bash
pip install deepspeech
pip install -r requirements.txt
```
You may or may not need some of the following dependencies. These are the lines I needed to run to finish my dependencies:
```bash
pip install pipwin
pipwin refresh
pipwin install pyaudio

pip install webrtcvad-wheels
pip install halo
pip install scipy
```

## 4. Run mic_vad_streaming
template:
```bash
python mic_vad_streaming.py -m path\to\model.pbmm -s path\to\scorer.scorer
```
(scorer is optional)