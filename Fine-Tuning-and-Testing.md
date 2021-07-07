# Overview 
This documentation shows how to tune a pre-trained model. The example here will use default the default model and scorer, and will tune the **model** using Wesley Pretsch's audio files. 

## 1. Environment Setup
If you have not already, make sure you follow the steps provided on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page

## 2. Tuning Data and Scripts
cd into /workspace

This will get DeepSpeech's .wav files and save them in an audio folder.
```bash
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/audio-0.9.3.tar.gz
tar xvf audio-0.9.3.tar.gz
```

Data folder and script setup
```bash
mkdir DeepSpeech/data/bm_test
cp DeepSpeech_BioMojo/scripts/tuning.sh DeepSpeech/bin
chmod u+x DeepSpeech/bin/tuning.sh
cat DeepSpeech/bin/tuning.sh
```

Load the original small scale data still in BioMojo's Github
```bash
cp DeepSpeech_BioMojo/data/* data/bm_test
```

Alternatively, you can load the audio files from the Google Drive.<br>
First, run the Zip_Database script in the Shared Drive. This will create a zip file called database.zip in the drive.<br>
Then, in your container on the server, cd into /workspace, then run
```bash
pip3 install gdown
gdown https://drive.google.com/uc?id=1i95IMZS5K3OCaXFcEI8yLq52G2iyd6Ft
unzip database.zip
mkdir DeepSpeech/data/bm_test
mv Database/* DeepSpeech/data/bm_test
```
** If you are loading audio from Google Drive, make sure you have emptied the bm_test directory first.

## 3. Model and Scorer
You can use any .pbmm (model) or .scorer (Scorer) you wish. These are just the default files. 

cd into /workspace
```bash 
cd DeepSpeech
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.pbmm
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.scorer
```

## 4. Checkpoint Data

Set up the directories in /DeepSpeech
```bash 
mkdir load_checkpoints
mkdir exports
mkdir fine_tuning_checkpoints
```

Get and unpack checkpoint data
```bash
cd load_checkpoints
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-checkpoint.tar.gz
tar -xvf deepspeech-0.9.3-checkpoint.tar.gz
```

Cleanup
```bash
mv deepspeech-0.9.3-checkpoint/* .
rm -r deepspeech-0.9.3-checkpoint
rm -r deepspeech-0.9.3-checkpoint.tar.gz
```

## 5. Tune the model

**Run from the DeepSpeech directory**. 
This is going to take a few minutes.
```bash
sh bin/tuning.sh
```
## 6. Test the Model
You can run just the test portion of fine-tuning using a custom test set. This 
can help identify the areas in which your model performs poorly
```bash
CUDA_VISIBLE_DEVICES=0 python3 DeepSpeech.py  --test_files path/to/test.csv --checkpoint_dir path/to/checkpoints/
```
## 7. Run the fine-tuned model

Create a mmap-able model for inference

```bash
deepspeech --model exports/output_graph.pbmm --audio audio/2830-3980-0043.wav
```
## 8. Exporting your model 
You can either export as a .pb file and turn that into a memory-mappable format (deprecated), or export the model as a tflite model. 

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

### Tflite export 
To export your model for tflite, you only need to add the flag to DeepSpeech
```bash
python DeepSpeech.py --load_checkpoint fine_tuning_checkpoints --export_tflite --export_dir exports
```
