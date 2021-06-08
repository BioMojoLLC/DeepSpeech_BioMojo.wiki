## 1. Environment Setup
If you have not already, make sure you follow the steps provided on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page

## 2. Get a Model/Scorer
If you are running your own model or your own scorer, you can skip this step. In this documentation example we get the DeepSpeech's default Model and Scorer.

```bash
apt install wget
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.pbmm
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.scorer
```

## 3. Get Testing Data
This is just the default DeepSpeech data. You can also run the model using BioMojo's audio files. 

```bash
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/audio-0.9.3.tar.gz
tar xvf audio-0.9.3.tar.gz
```

## 4. Run The Model
Basic template to run Deep Speech:
```bash
deepspeech --model path/to/model --scorer path/to/scorer --audio path to/WAV/file
```
Using Default model, scorer, and audio file: 
Audio file 2830-3980-0043.wav contains "experience proves this"
```bash
deepspeech --model deepspeech-0.9.3-models.pbmm --scorer deepspeech-0.9.3-models.scorer --audio audio/2830-3980-0043.wav
```