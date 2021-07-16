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
This model does really wel


### 🔹 Optimizing Strategy
There are three parameters that have a significant impact on the performance of a model. 
* Number of Epochs: How "long" we train for.
* Dropout Rate: How frequently the model forgets what is learned. (Helps with generalization)
* Learning Rate: How aggressively we want the model explore and search for new patterns.

Learning Rate and Dropout both have an impact on what is learned in training. Because they are not independent, you have to find the optimal **pair** of values for training. The way we do this is by holding Learning Rate fixed, and adjust the Dropout Rate for a range of values and select the model with the best performance.

We used the epoch range of 10-15 to identify the optimal values of Learning Rate and Dropout rate. Because there is a distributed effect on the performance, the models arrive at performance ranges at slightly different times. We want to use values that have the best **distribution** of performance in the target 10-15 range. 

### Optimal Values
There are two primary value pairs that we found to have great results. 
* Learning Rate 0.0004, Dropout Rate 0.35
* Learning Rate 0.35, Dropout Rate 0.29

The results are summarized in the following table:
|Epoch|Learning Rate|Dropout Rate|Custom|Common Voice|Librispeechz|
|:-:|:-:|:-:|:-:|:-:|:-:|
|10|0.0004|0.35|0.1957|.5714|.1655|
|15|0.0004|0.35|.1802|.5737|.1680|
|10|0.0005|0.29|.2053|.5764|.1641|
|15|0.0005|0.29|.1885|.5749|.1668|
There are a few things to note about the difference between the models:

