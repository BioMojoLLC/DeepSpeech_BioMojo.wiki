We created a small scale Google Drive based database to store and manage audio data. The process is centered around the idea of a recording session. Each recorder gets a unique four digit number session ID. Each wav file they create is named as following: "sessionID-recordingNumber.wav". For example, The file name for the 19th recording in a session ID of 1053 would be "1053-19.wav". This naming convention allows for easy logic for making sessions, managing a large quantity of file names, and splitting the database up by session if we so choose.  

We managed the sessions using two Google Colab scripts, MakeSessions.ipynb and FinishSessions.ipynb. 

This process involved the following steps: 
1.  Reaching out to a potential recorder. Determining how much time they are willing to spend recording. 
2. Assign the recorder a session. 
3. Validate that the recordings meet DeepSpeech specifications and are accurate recordings. 
4. Close out a session.
5. Split the database into train/dev/test splits. 

### 1. 