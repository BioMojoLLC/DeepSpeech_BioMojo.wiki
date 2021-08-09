# Overview 
To run deepspeech to transcribe text, all you need is:
* a .pbmm file   (Model). 
* a .scorer file (Scorer)
* a .wav file    (Audio)
You can then run DeepSpeech from the command line. The following documentation shows a basic example of setting this up and running DeepSpeech. You can use your own custom versions of any of these files to run DeepSpeech. 

## 1. Environment Setup
If you have not already, make sure you follow the steps provided on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page

## 2. Get a Model/Scorer
This is just DeepSpeech's default English model and scorer. If you are running your own model or your own scorer, you can skip this step.  

```bash
apt install wget
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.pbmm
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.scorer
```

## 3. Get Testing Data
This is just the build in DeepSpeech data. You can get and use any audio file you like.

```bash
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/audio-0.9.3.tar.gz
tar xvf audio-0.9.3.tar.gz
```
Audio file 2830-3980-0043.wav contains "experience proves this"

## 4. Run The Model
Template to run DeepSpeech with just the model:
```bash
deepspeech --model path/to/model --audio path/to/WAV/file
```

Template to run DeepSpeech with the model and scorer:
```bash
deepspeech --model path/to/model --scorer path/to/scorer --audio path/to/WAV/file
```

Using the default model, scorer, and audio file: 
```bash
deepspeech --model deepspeech-0.9.3-models.pbmm --scorer deepspeech-0.9.3-models.scorer --audio audio/2830-3980-0043.wav
```