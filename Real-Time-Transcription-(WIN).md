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
Before you can install the requirements, you need to follow the directions at this [link](https://github.com/spatialaudio/portaudio-binaries) to get and setup the portaudio binaries. Its a fairly tedious set of steps, be warned. 

```cd``` into your mic_vad_streaming folder, install the requirements
```bash
pip install -r requirements.txt
```