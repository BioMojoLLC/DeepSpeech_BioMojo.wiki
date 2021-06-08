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

Load Biomojo's scripts and audio files into DeepSpeech and mark the script as executable
```bash
cd DeepSpeech
mkdir data/bm_test
cp ../DeepSpeech_BioMojo/data/* data/bm_test
cp ../DeepSpeech_BioMojo/scripts/tuning.sh bin
chmod u+x bin/tuning.sh
cat Biomojo_DeepSpeech/bin/tuning.sh
cat Biomojo_DeepSpeech/data/bm.csv
```

## 3. Model and Scorer
You can use any .pbmm (model) or .scorer (Scorer) you wish. These are just the default files. 

cd into /DeepSpeech
```bash 
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.pbmm
wget https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-models.scorer
```

## 4. Checkpoint Data

Set up the directories
```bash 
mkdir DeepSpeech/load_checkpoints
mkdir DeepSpeech/exports
mkdir DeepSpeech/fine_tuning_checkpoints
```

Get and unpack checkpoint data
```bash
cd DeepSpeech/load_checkpoints
curl -LO https://github.com/mozilla/DeepSpeech/releases/download/v0.9.3/deepspeech-0.9.3-checkpoint.tar.gz
python3
import shutil
shutil.unpack_archive("deepspeech-0.9.3-checkpoint.tar.gz", "deepspeech-0.9.3-checkpoint")
quit()
```

Cleanup
```bash
mv deepspeech-0.9.3-checkpoint/deepspeech-0.9.3-checkpoint/* ./
rm -r deepspeech-0.9.3-checkpoint
rm -r deepspeech-0.9.3-checkpoint.tar.gz
```

## 5. Tune the model

This is going to take a few minutes
```bash
sh bin/tuning.sh
```

## 6. Run the fine-tuned model

### Create a mmap-able model for inference
```bash
python3 util/taskcluster.py --source tensorflow --artifact convert_graphdef_memmapped_format --branch r1.15 --target .

convert_graphdef_memmapped_format --in_graph=/exports/output_graph.pb --out_graph=/exports/output_graph.pbmm
```

### Run it!
```bash
deepspeech --model exports/output_graph.pbmm --audio audio/2830-3980-0043.wav
```