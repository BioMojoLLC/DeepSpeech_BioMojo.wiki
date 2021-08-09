## 1. Set up your environment
Make sure to follow the steps outlined in [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) to get your environment set up to run DeepSpeech
 
## 2. Running a Test
The act of actually running a test is very simple. Just specify the test file, checkpoint directory, and any (optional) scorer you wish to include in the test. 

```bash 
python -u Deepspeech.py --test_files /path/to/test.csv --load_checkpoint_dir /path/to/checkpoint/ --scorer /path/to/scorer.scorer
```
## 3. Interpreting the Results
The output of running the test looks something like the following:
```bash
Testing model on cv-corpus/clips/cv-test2.csv
Test epoch | Steps: 632 | Elapsed Time: 0:02:56                                                                                          
Test on cv-corpus/clips/cv-test2.csv - WER: 0.455496, CER: 0.283215, loss: 45.437840
--------------------------------------------------------------------------------
Best WER: 
--------------------------------------------------------------------------------
WER: 0.000000, CER: 0.000000, loss: 31.154957
 - wav: file://cv-corpus/clips/common_voice_en_697974.wav
 - src: "please stop the recording by pressing the button again when you have finished reading this sentence"
 - res: "please stop the recording by pressing the button again when you have finished reading this sentence"
--------------------------------------------------------------------------------
WER: 0.000000, CER: 0.000000, loss: 28.553116
 - wav: file://cv-corpus/clips/common_voice_en_20302423.wav
 - src: "at one time there were many coal mines in north staffordshire"
 - res: "at one time there were many coal mines in north staffordshire"
--------------------------------------------------------------------------------
WER: 0.000000, CER: 0.000000, loss: 23.012711
 - wav: file://cv-corpus/clips/common_voice_en_675121.wav
 - src: "the boy took them to the cliff where he had been on the previous day"
 - res: "the boy took them to the cliff where he had been on the previous day"
--------------------------------------------------------------------------------
WER: 0.000000, CER: 0.000000, loss: 21.751331
 - wav: file://cv-corpus/clips/common_voice_en_651203.wav
 - src: "a drowning man will clutch at a straw"
 - res: "a drowning man will clutch at a straw"
--------------------------------------------------------------------------------
WER: 0.000000, CER: 0.000000, loss: 18.741430
 - wav: file://cv-corpus/clips/common_voice_en_19666520.wav
 - src: "the operatic soprano sarah fox was born in the village and attended giggleswick school"
 - res: "the operatic soprano sarah fox was born in the village and attended giggleswick school"
--------------------------------------------------------------------------------
Median WER: 
--------------------------------------------------------------------------------
WER: 0.400000, CER: 0.250000, loss: 17.714415
 - wav: file://cv-corpus/clips/common_voice_en_212076.wav
 - src: "how would you like to get a ticket next week"
 - res: "how would you like to get tiennette"
--------------------------------------------------------------------------------
WER: 0.400000, CER: 0.095238, loss: 15.277008
 - wav: file://cv-corpus/clips/common_voice_en_696015.wav
 - src: "johnathan assessed the situation carefully"
 - res: "jonathan asses the situation carefully"
--------------------------------------------------------------------------------
WER: 0.411765, CER: 0.152174, loss: 38.727333
 - wav: file://cv-corpus/clips/common_voice_en_95362.wav
 - src: "you can try using an eye tracker to accomplish this but the precision isnt quite high enough"
 - res: "in contributing an i tracked to accomplish this but the precision is quite high enough"
--------------------------------------------------------------------------------
WER: 0.416667, CER: 0.216216, loss: 71.196777
 - wav: file://cv-corpus/clips/common_voice_en_445659.wav
 - src: "after the prince had been rescued he showed evidence of stockholm syndrome"
 - res: "after the prince had indeed he showed even of stockholm and rode"
--------------------------------------------------------------------------------
WER: 0.416667, CER: 0.283582, loss: 52.653210
 - wav: file://cv-corpus/clips/common_voice_en_23353381.wav
 - src: "however he was removed after two innings with soreness in his elbow"
 - res: "however he was removed after two inanimateness elbow"
--------------------------------------------------------------------------------
Worst WER: 
--------------------------------------------------------------------------------
WER: 1.000000, CER: 0.416667, loss: 21.859032
 - wav: file://cv-corpus/clips/common_voice_en_19757749.wav
 - src: "eskimos do not rub noses"
 - res: "as amos did not repose"
--------------------------------------------------------------------------------
WER: 1.000000, CER: 0.736842, loss: 20.253258
 - wav: file://cv-corpus/clips/common_voice_en_20890435.wav
 - src: "from south to north"
 - res: "romano"
--------------------------------------------------------------------------------
WER: 1.000000, CER: 0.272727, loss: 17.291494
 - wav: file://cv-corpus/clips/common_voice_en_603845.wav
 - src: "were having hamburgers"
 - res: "we are having ambages"
--------------------------------------------------------------------------------
WER: 1.090909, CER: 0.618421, loss: 180.490189
 - wav: file://cv-corpus/clips/common_voice_en_19557549.wav
 - src: "they now typically use european instruments film extracts and recorded music"
 - res: "the not because obedience to men than a star and the comic could"
--------------------------------------------------------------------------------
WER: 1.500000, CER: 0.583333, loss: 17.497221
 - wav: file://cv-corpus/clips/common_voice_en_599362.wav
 - src: "itching palm"
 - res: "i can put"
--------------------------------------------------------------------------------
```
That's a lot of output! Lets break it down:
* WER (Word Error Rate) - This is an average across all files ran against. It is represented as a percentage from 0-1. This tells you how much the model messed up individual words. If this is high, you may want to re-build your scorer (language model). Notice there is an **average WER on the 3rd line of output**. This is very useful in quick model evaluation.
* CER (Character Error Rate) - Represented as a percentage from 0-1. This tells you how often the audio model got characters wrong. Since the audio model maps sequences of audio to sequences of characters, if this is high, you need to re-tune your audio model. 
* Loss - While not the main number you will care about, you can still check out how loss is calculated [here](http://www.cs.toronto.edu/~graves/preprint.pdf)
* Best WER - the best 5 file transcriptions
* Median WER - the median 5 file transcriptions
* Worst WER - the worst 5 file transcriptions

Usually when recording the performance of models we only record the average WER displayed in the 3rd line in the above output. This number gives us a quick way to grade models and identify weak points using different tests. 

## 3. Utility of Tests
The purpose of testing ML models is to give the model a dataset **it has never seen before** and evaluate it's performance. We want to gauge whether our model has generalized what it has learned accurately, and can be used in new environments. If a model does well in training and poorly on a test set, then we have not generalized to the problem, and likely overfit our training. Overfitting is when we learn "too much" from the training data. We only want to learn information from the training set that represents the general problem, not the specific set of data we provide.

Test sets are represented by a csv file with:
1. Paths to audio files (from the csv file)
2. Sizes of those files
3. Transcripts of the audio

We made a script that will cut up a larger set of data into smaller sets and save them. Ask Ryan or Jacob for access to these scripts on the google drive. These scripts can:
* Remove and return a random selection of files. Specified by a percent from 0-1.
* Remove and return all files with an associated set of sentences.
* Remove and return all files with an associated set of sessions.

### Custom Tests TODO Remove this info from this wiki
We constructed ```general-test.csv``` for the purpose of identifying overfitting in our models that we train. We theorized three main ways the model could overfit our data:
* The model could learn the specific voices we used and not generalize to new voices. voices-test.csv was made to identify if this has occurred.
* The model could learn the specific sentences we used and not generalize to new sentences. sentences-test was made to identify if this has occurred. 
* The model could learn any of the small amount of data we used. We made random-test.csv to identify general overfitting to our dataset. 

This test set is composed of sentences, voices, and files the model has never seen. This set is extremely small and not a good representation of how well a model will do in the deployment environment. To improve this test, we would need To scale up audio collecting and sentence generating operations significantly. 

## 4. LibriSpeech Testing
The entire LibriSpeech dataset is ~1000 hours long, and was carefully selected from read audio books in the LibriVox project. Due to the high-quality nature of this audio data, it is commonly used as a benchmark for assessing audio models. The [DeepSpeech GitHub documentation](https://github.com/mozilla/DeepSpeech/releases/tag/v0.9.3) cites a 7.06% WER for their default English model on the full LibriSpeech clean test set. 

### Custom Dataset (~54 mins of data)
This test is created as a random selection of 19% of the official LibriSpeech ASR corpus clean test set (librivox-test-clean.csv). This allows the test to run in around 20 minutes in the worst case and yield approximately similar results to the full test set. 

The name of this test file is ```ls-test2.csv``` and is located on the BioMojo Google drive. The data needed to run ```ls-test2.csv``` is located in the ```deepspeech_v1:latest``` image on the BioMojo server. 

### Download the Full Dataset
To download the entire dataset, run ```DeepSpeech/bin/import_librivox.py```. Be mindful, this may take a few hours. 


## 5. Common Voice Testing
[Common Voice](https://commonvoice.mozilla.org/en?gclid=CjwKCAjwlrqHBhByEiwAnLmYUHs5IKGDYW4xuJg-bSzVnGI5ortmoQuDUUfKgwBX3yRPtkzyowL-SxoCMFYQAvD_BwE) is a Mozilla project to collect audio data for training models. This dataset does not include extensive medical terminology, and thus is not good for training in our use case. We can still use this data for testing and checking for regression in our models with general English transcription. Common Voice was made for large scale audio collection. Due to this nature, there is less rigorous validation, more noise, and wider variety within the datasets making this set significantly harder for DeepSpeech models to transcribe. 

### Custom Dataset (~1 hour of data)
This test is a random 4% selection from the official Common Voice test set (test.csv). This allows the test to run in around 15 minutes in the worst case and yield approximately similar results to the full test set. 

The name of this test file is ```cv-test.csv``` and is located on the BioMojo Google drive. The data needed to run ```cv-test.csv``` is located in the ```deepspeech_v1:latest``` image on the BioMojo server. 

### Download the Full dataset
You can download the Common Voice datasets [here](https://commonvoice.mozilla.org/en/datasets). To do this from the command line you just need to follow the link, enter an email, click the two checkboxes, and copy the link to the **Download English** button. Paste the link in a text editor and put a "\\" (without the quotation marks) before every "&". Run ```wget "URL" your-Edited-URL``` to download the data. 

The Common Voice data does not come downloaded in a DeepSpeech-recognizable format. You need to run ```python DeepSpeech/bin/import_cv2.py /path/to/cv-corpus``` to reformat the downloaded data. 