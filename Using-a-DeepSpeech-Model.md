# Overview 
To run deepspeech to transcribe text, all you need is:
* a .pbmm file   (Model). 
* a .scorer file (Scorer)
* a .wav file    (Audio)
You can then run DeepSpeech from the command line. The following documentation shows a basic example of setting this up and running DeepSpeech. You can use your own custom versions of any of these files to run DeepSpeech. 

## 1. Environment Setup
If you have not already, make sure you follow the steps provided on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page

## 2. Get a Model/Scorer
If you are running your own model or your own scorer, you can skip this step. This is just DeepSpeech's default english model and scorer. 

```bash
apt install wget
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.pbmm
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.scorer
```

## 3. Get Testing Data
This is just the default DeepSpeech audio data. You can also run the model using BioMojo's audio files. 

```bash
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/audio-0.9.3.tar.gz
tar xvf audio-0.9.3.tar.gz
```
Audio file 2830-3980-0043.wav contains "experience proves this"

## 4. Run The Model
Basic template to run Deep Speech:
```bash
deepspeech --model path/to/model --scorer path/to/scorer --audio path to/WAV/file
```
Using Default model, scorer, and audio file: 
```bash
deepspeech --model deepspeech-0.9.3-models.pbmm --scorer deepspeech-0.9.3-models.scorer --audio audio/2830-3980-0043.wav
```

## 6. Exporting Models
You can either export as a .pb file and turn that into a memory-mappable format (deprecated), or export the model as a TFLite model. 

### Memory-Mappable:
After tuning, you will need to export the model with the new fine tuning checkpoints.
```bash
CUDA_VISIBLE_DEVICES=0 python3 DeepSpeech.py --load_checkpoint_dir fine_tuning_checkpoints --export_dir exports
```
Convert exported model
```bash
python3 util/taskcluster.py --source tensorflow --artifact convert_graphdef_memmapped_format --branch r1.15 --target .
./convert_graphdef_memmapped_format --in_graph=exports/output_graph.pb --out_graph=exports/output_graph.pbmm
```

### TfLite export 
To export your model for tflite, you only need to add the flag to DeepSpeech
```bash
python3 DeepSpeech.py --load_checkpoint fine_tuning_checkpoints --export_tflite --export_dir exports
```
