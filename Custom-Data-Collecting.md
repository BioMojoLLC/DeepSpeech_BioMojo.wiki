We created a small scale Google Drive based database to store and manage audio data. The process is centered around the idea of a recording session. Each recorder gets a unique four digit ID representing a session. Each wav file they create is named as following: ```sessionID-recordingNumber.wav```. For example, The file name for the 19th recording in a session with the ID of 1053 would be ```1053-19.wav```. This naming convention allows for easy logic for making sessions, managing a large quantity of file names, and splitting the database up by session if we so choose.  

We managed the sessions using two Google Colab scripts, MakeSessions.ipynb and FinishSessions.ipynb. 

This process involved the following steps: 
1. Reaching out. Determining how much time they are willing to spend recording. 
2. Make a session. 
3. Validate the recordings. Check for the proper specs and recording accuracy. Resample anywhere necessary.
4. Finish a session.
5. Split the database into train/dev/test splits. 

***
### 1. Reaching out
This step is not necessary if generating synthetic data.

The primary goal when asking people if they want to donate audio recordings is to find out how much time they want to spend recording. Generally, it takes one minute to record each sentence in the worst case. If they want to spend an hour, then 50-60 sentences is a good number. If less than an hour, then 25-40 is a good number. 

### 2. Make a session 
The script, MakeSessions.ipynb has three variables that must be edited to create a new recording session.

```session_id```: This needs to be a unique number not already in the database. Manually increment it's value each time the script gets ran.

```session_length```: This is the number of sentences we will ask for them to record.

```is_for_replica_studio```: Replica Studio is a synthetic audio generating software. It has poor pronunciations for medical terms, so when this value is set to true, the script will convert all occurrences of medical vocabulary terms into the phonetic spellings and save that into the data recording file. This allows for easy copy and pasting from the file into Replica Studio.

Once the script is finished go to the **Upload** folder. Find the folder with the associated session ID and share it with the correct person. 

### 3. Validate the Recordings
When a recorder is finished with a session, you need to validate a few things.
* Check that the transcripts match the actual audio for a few of the files in the session. 
* Make sure that the audio files are on Mono recording channel, and 16000 Hz. This can be done by downloading some files and checking them in audacity. 
* If any of the files don't match the above specs, follow the instructions in the **Resampling** section. 
* After resampling, re-upload the files to the correct upload folder. 
* Sometimes people put the audio files in a new folder in their session folder. Make sure to move the audio out of the folder so that the .csv file and .wav files are in the same directory. 

####  Resampling
If any recordings are set to **Stereo** (two recording channels), you need to manually switch each recording to mono. On the recording, click **Audio Track** -> **Split Stereo to Mono**. 

If any are not at a Project Rate of 16000 Hz, change the Project Rate in the bottom left to 16000 Hz. 

To export your changes to a batch of files, click **File** -> **Export** -> **Export Multiple** and select the folder to save to. Re-upload the files to the correct Google Drive folder. 

### 4. Finish Sessions
Once you have validated the data, you can use the FinishSessions.ipynb script to close a session out. There are another three variable you need to change:

```session_id```: The ID of the session to collect
```is_synthetic```: If the session was a synthetic session, flip this to ```True```. This will mark the folder in archive as synthetic.
```is_for_replica_studio```: If the session is from Replica Studio, flip this to ```True```. This will make the script flip all phonetic spellings of words into actual spellings.

Just enter the id of the session you'd like to collect, and run the script. If **anything** goes wrong, you will see it in the output and nothing will be saved to the database.

If **any** of the following errors exist, the script will do nothing:
* Misspelled/Invalid file names
* Requested files were not provided
* Files exist that are not at a sample rate of 16000hz
* Files exist that are not recorded with a Mono (single) recording track.
* Files already exist in the Database directory. 

Once the script is finished running, check the **Archive** folder to ensure the session was moved and named correctly. If you see the session there, then everything went smoothly and there were no errors. Otherwise, check the script's output and correct any errors found. 

### 5. Split Data
Once you have collected a sufficient amount of data, you can split it into Train/Dev/Test splits. In training, you need to have a set of data to train against, a set to "tune" training hyperparameters, and a set to test the final trained model. To eliminate bias, the validation and test sets should be comprised of data the model has never seen before. 

In the shared drive, there is a script called DataWrangling.ipynb. This script cuts up our small dataset based on the immediate state of the database. To gain access to this script, ask Jacob or Ryan. 

There are five main code blocks of interest:
#### 1. Database Importing
This section does not need to be edited. This section imports the entire database into an easy format to work with. Using the session ID and recording number (tuple) as a pandas DataFrame MultiIndex.

#### 2. Splitting Functions
The second block defines functions that slice data out of a data frame based on the defined logic, and return the sliced out data. The most useful of these is remove_random_percent(). This function removes a random percent (represented as a value 0-1) from the DataFrame parameter, and returns the removed values as a DataFrame.
 
#### 3. Data Splitting Logic
This is where the fun stuff happens. In this section you separate the DataBase into train, dev, and test sets using your _best_ Data Science skills. You can learn more about the way I split our custom data sets in the document {**INSERT DOC NAME**}. 

#### 4. Reformatting/ Validating Sets
This section reformats the train/dev/test sets into a format ready for DeepSpeech. It also checks to ensure that you didn't mess up and lose any data while splitting.

#### 4. Saving Data
**This section is sensitive.** You need to make sure you have this commented out when developing the datasets. You do not want to accidentally overwrite any prior splits. When you are ready, rename the files in this section and save your datasets. 
