# Overview 
This documentation shows how to tune a pre-trained model using DeepSpeech. Then we explain how to export a model for transcription. This guide assumes you are working on a container made using the steps provided on the [Portainer Containers](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Portainer-Containers) page.
## 1. Virtual Environment Setup
If you have not already, make sure you follow the steps provided on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page.

## 2. Tuning Data and Scripts
Load the audio files from the Google Drive.
First, run the Zip_Database script in the Shared Drive. This will create a zip file called database.zip in the drive.
You will need the file id of this zip file. To get the id:
1. Right click on the file
2. Click **Get Link**
3. Copy the text after "https://drive.google.com/file/d/" in the link that looks a little like: <br>"HF6ugkD2s9j-R4N8fCk7H1lDr5iu7nNi1"
```bash
pip3 install gdown
gdown https://drive.google.com/uc?id=GET_ID_FROM_DRIVE_FILE
unzip database.zip
mkdir DeepSpeech/data/bm_test
mv Database/* DeepSpeech/data/bm_test
```
** If you are loading audio from Google Drive, make sure you have emptied the bm_test directory first.

Script setup. Assumes you have cloned the DeepSpeech_BioMojo github outside of the DeepSpeech directory
```bash
mkdir DeepSpeech/data/bm_test
cp DeepSpeech_BioMojo/scripts/tuning.sh DeepSpeech/bin
chmod u+x DeepSpeech/bin/tuning.sh
cat DeepSpeech/bin/tuning.sh
```

## 3. Checkpoint Data
We used the load_checkpoints directory to always hold the default model checkpoint data. <br>
We then export any .pbmm or .tflite model to the exports directory<br>
Any fine tuning we complete can save to fine_tuning_checkpoints<br>
```bash 
cd DeepSpeech
mkdir load_checkpoints
mkdir exports
mkdir fine_tuning_checkpoints
```

Get and unpack default checkpoint data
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
## 4. The Tuning Script
This section is dedicated to discussing how to utilize the fine tuning script located [here](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/blob/main/scripts/tuning.sh). 
### What are the Parameters?
```--load_checkpoint_dir```: Specifies the model checkpoint to begin training from.

```--save_checkpoint_dir```: Specifies the model checkpoint to save as. This will create a directory if it doesn't already exist.

```--epochs```: This is the number of epochs to train for. If 1 epoch is specified, you will see the program output "training: epoch 0". The model at the end of epoch "0" will be saved.

```--learning_rate```: This is how fast the model will explore new values. This can make the model "wrong" more often, but find better information faster. We generally find a value between 0.0001 and 0.0005 works best. This is a parameter we are interested in optimizing through training multiple models with different values.

```--dropout_rate```: This parameter affects how fast we lose information we learn. This value is similar to learning rate in that the optimal value needs to be found through trial and error. This value and learning rate have an effect on one another since they both operate on the information learned in training. **A change in learning rate will change the optimal dropout rate.**

```--max_to_keep```: This will specify how many checkpoints to save in the same "save" checkpoint directory. We keep this value at 1 and manually save each checkpoint using the load and save checkpoint flags. We have not experimented with larger values and how to access individual checkpoints in a checkpoint directory. For future work, we can speed up our training and testing process by specifying a large number to keep and testing each epoch saved in the directory. However, this process is currently unknown.

```--(train/dev/test)_batch_size```: We used 4 for the training batch size and 2 for the dev batch size. Increasing these values can improve the speed of training. There are two major downsides to using higher values. 1) Increasing these values may cause Object-Out-of-Memory (OOM) program crashes. 2) Your model may also perform poorer if you train with higher values. 

```--n_hidden 2048```: This effects the shape of the DeepSpeech deep learning model. If you change this number when using the DeepSpeech pre-trained model, the program will break.

### Other pieces
```export CUDA_VISIBLE_DEVICES=0```: You can only train deepspeech with **one** GPU. You can either use GPU 0 or 1 if you have two GPUS. This is useful for sharing server resources with other coworkers, or if possible, running multiple (2) training/testing processes at once. 

```bm_dir="./data/bm_test"```: This variable gets passed into the DeepSpeech training command. This specifies the directory of the .wav and csv files relative to the DeepSpeech directory. 

```train_csv="${bm_dir}/general-train.csv"```: This variable specifies csv file representing the training data.

```dev_csv="${bm_dir}/general-dev.csv"```: Similar to train_csv, this specifies the csv file for validation during training.
## 5. Run Fine Tuning

**Run from the DeepSpeech directory**. 
This is going to take a few minutes.
```bash
sh bin/tuning.sh
```

# Exporting Models
You can either export as a .pb file and turn that into a memory-mappable format (deprecated), or export the model as a TFLite model. 

## Memory-Mappable:
After tuning, you will need to export the model with the new fine tuning checkpoints.
```bash
CUDA_VISIBLE_DEVICES=0 python3 DeepSpeech.py --load_checkpoint_dir fine_tuning_checkpoints --export_dir exports
```
Convert exported model
```bash
python3 util/taskcluster.py --source tensorflow --artifact convert_graphdef_memmapped_format --branch r1.15 --target .
./convert_graphdef_memmapped_format --in_graph=exports/output_graph.pb --out_graph=exports/output_graph.pbmm
```

## TfLite Export 
This requires you are using a TFLite virtual environment. Ensure that you have set up and activated a virtual environment for TFLite. Steps on the [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) page.

To export your model for tflite, you only need to add the flag to DeepSpeech
```bash
python3 DeepSpeech.py --load_checkpoint_dir fine_tuning_checkpoints --export_tflite --export_dir exports
```