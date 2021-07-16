To select a model with the best training parameters, we made a google sheet [Models WER Comparison](https://docs.google.com/spreadsheets/d/1oG864b5wLVGUqkFgrgmciZAOpKXwWGwi/edit#gid=2036054904). This document keeps track of how models perform on different test sets with different tuning parameters. In this page, we document how we can use this information to select the optimal model. The document is pictured below:

![](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/blob/main/images/Models%20WER%20Comparison.PNG)



## Use Case
This model will be used to transcribe audio from a Doctor-Patient interaction, specifically from the doctor's side. The model will need to be able to transcribe the terminology used by the medical student when speaking to a patient. The model can also be more specialized for the question side of a Q/A type conversation, (better recognition with voice inflection). The model will not have to transcribe much audio outside of this scope, thus some loss of pre-trained knowledge is acceptable.

## The Final Model 
The name for this model in our comparison Document is "E15_DR35_LR4". We trained this model as a fine tuning of the official DeepSpeech 0.9.3 release model. We trained for 15 Epochs using our in-house custom datasets, and did not use any data augmentation. To see how the base model was trained, see the [0.9.3 Release Notes](https://github.com/mozilla/DeepSpeech/releases/tag/v0.9.3). 
```bash 
python -u DeepSpeech.py --noearly_stop \
  --train_files data/bm_test/general-1h-train.csv \
  --dev_files data/bm_test/general-1h-dev.csv \
  --train_batch_size 4 \
  --dev_batch_size 2 \
  --n_hidden 2048 \
  --epochs 15 \
  --max_to_keep 1 \
  --load_cudnn \
  --learning_rate 0.0004 \
  --dropout_rate 0.35
```
In the following sections, we discuss how we selected the Learning Rate, Dropout Rate, and number of Epochs. 

### 🔹 Optimizing Performance
There are three parameters that have a significant impact on the performance of a model. 
- Number of Epochs: How "long" we train for
- Dropout Rate: How frequently we "forget" what we've learned (use higher numbers to simulate having more data)

Learning Rate (LR) and Dropout Rate both have a large impact on the training of a model. To determine the best pair of values, we have to hold one variable fixed and find an optimal value for the other. We can create a few of these parameter "pairs" this way and evaluate which is the best option. I started with a fixed Learning rate and then found the optimal Dropout Rate for that Learning Rate. I did this for two Learning Rates (.0004 and .0005). 

#### LR 0.0004, DR .29
#### LR 0.0005,


### 🔹 Number of Epochs
