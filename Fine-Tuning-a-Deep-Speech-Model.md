# Overview 
This documentation shows how to tune a pre-trained model. The example here will use default the default model and scorer, and will tune the **model** using Wesley Pretsch's audio files. 

## 1. Environment Setup
If you have not already, make sure you follow the steps provided on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page

## 2. Audio Files
The following commands will make an audio folder with DeepSpeech's default files. 

cd into /workspace
```bash
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/audio-0.9.3.tar.gz
tar xvf audio-0.9.3.tar.gz
```

