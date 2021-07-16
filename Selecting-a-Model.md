To select a model with the best training parameters, we made a google sheet [Models WER Comparison](https://docs.google.com/spreadsheets/d/1oG864b5wLVGUqkFgrgmciZAOpKXwWGwi/edit#gid=2036054904) picrtured below. This document keeps track of how models perform on different test sets with different tuning parameters. In this page, we discuss how we can interpret this information to select the optimal model. 

Models WER Comparison:

![](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/blob/main/images/Models%20WER%20Comparison.PNG)



## Use Case
This model will be used to transcribe audio from a Doctor-Patient interaction, specifically from the doctor's side. The model will need to be able to transcribe the terminology used by the medical student when speaking to a patient. The model can also be more specialized for the question side of a Q/A type conversation, (better recognition with voice inflection). The model will not have to transcribe much audio outside of this scope, thus some loss of pre-trained knowledge is acceptable.

## The Final Model 
The name for this model in our comparison document is "E15_DR35_LR4". We trained this model as a fine tuning of the official DeepSpeech 0.9.3 release model. We trained for 15 Epochs using our in-house custom datasets, and did not use any data augmentation. To see how the base model was trained, see the [0.9.3 Release Notes](https://github.com/mozilla/DeepSpeech/releases/tag/v0.9.3). 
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
//TODO compare base model to ours

### 🔹 Optimizing Strategy
There are three parameters that have a significant impact on the Word Error Rate (WER)/ of a model. 
* Number of Epochs: How "long" we train for.
* Dropout Rate: How frequently the model forgets what is learned. (Helps with generalization)
* Learning Rate: How aggressively we want the model explore and search for new patterns.

Learning Rate and Dropout both have an impact on what is learned in training. Because they are not independent, we have to find the optimal **pair** of values for training. The way we do this is by holding Learning Rate fixed, and adjust the Dropout Rate for a range of values and select the model with the best WER on our tests.

We used the epoch range of 10-15 to identify the optimal values of Learning Rate and Dropout rate. Because there is a distributed effect on the performance, the models arrive at performance values at slightly different times. Due to this behavior, we want to use values that have the best **distribution** of performance in the target 10-15 range. 

### Optimal Values
There are two optimized parameter pairs that we have assessed. One has more conservative values, choosing to forget more and explore less. The other is more aggressive, forgetting less of what it learns and exploring new values faster. 
* Learning Rate 0.0004, Dropout Rate 0.35 (Conservative)
* Learning Rate 0.0005, Dropout Rate 0.29 (Aggressive)

The performance results are summarized in the following table of WER values:
|Model|Epoch|Learning Rate|Dropout Rate|Custom|Common Voice|LibriSpeech|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Conservative|10|0.0004|0.35|0.1957|.5714|.1655|
|Conservative|15|0.0004|0.35|.1802|.5737|.1680|
|Aggressive|10|0.0005|0.29|.2053|.5764|.1641|
|Aggressive|15|0.0005|0.29|.1885|.5749|.1668|

There are a few things to note about the difference between the models:
* The Conservative model has a 0.83% lower WER on our custom data.
* The Conservative model generalized to the tougher Common Voice dataset .12% better.
* The Aggressive model remembered more general English transcription, shown by a .12% better performance on the LibriSpeech test. 

The conclusion we can reach from this is that the difference is relatively negligible, but the Conservative model still has an overall better performance.

 If we wanted to spend further time testing new models, we could further lower the learning rate and increase the dropout rate and see how that model performs. 
