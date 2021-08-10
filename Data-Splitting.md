# Data Wrangling Overview
Once you have collected a sufficient amount of data, you can split it into Train/Dev/Test splits. Also known as the Train/Validation/Test sets. In training, you need to have a set of data to train with, a set to "tune" training hyperparameters, and a set to test the final trained model. To eliminate bias, the validation and test sets should be composed of data the model has never seen before. 

The general strategy behind data splitting is to use most of your data for training. You don’t need much for the dev and test sets. A common ratio for the sets is a 80- 10-10(%), train-dev-test split. Some do maybe a 70-15-15 split. This is up to your discretion, but you want to have as much data to train on as possible, while also being able to have an accurate test and validation set.

# How do you do it?
In the shared drive, there is a script called Data_Wrangling.ipynb. This script cuts up our small dataset based on the immediate state of the database. To gain access to this script, ask Jacob or Ryan. 

There are five main code blocks of interest:
## 1. Import the Database
This section does not need to be edited. This section imports the entire database into an easy format to work with. Using the session ID and recording number (tuple) as a pandas DataFrame MultiIndex. The best way to understand all of this is through visuals. When you import the database csv into the script, the DataFrame looks a little like the following:

![](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/blob/main/images/dataframe_read.png)

As you can see, the row indices are represented by integers. The wav_filename column contains filename strings. The row of “...” characters represent a hidden row, in this case that is the wav_filesize column. Lastly, there is the transcript column. This is the format imported by pandas when you read in the csv. 
What we want is a DataFrame with a MultiIndex for the rows. This MultiIndex will allow us to easily select by session and do integer logic on the recording numbers in the sessions. Let's take a look at how it is formatted _after_ we import the Database. 

![](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/blob/main/images/database_formatted.png)

As you can see, we now have indices representing the actual logic behind our Database. You can access session 1002 with a command like ```db_df.loc[1002]```.

## 2. Splitting Functions
The second block defines functions that slice data out of a data frame based on the defined logic, and return the sliced out data. The most useful of these is ```remove_random_percent()```. This function removes a random percent (represented as a value 0-1) from the DataFrame parameter, and returns the removed values as a DataFrame. We have 3 functions. 

## 3. Data Splitting Logic
This is where the fun stuff happens. In this section you separate the DataBase into train, dev, and test sets using your best Data Science skills. You can learn more about my personal approach to split our custom data sets in the Iteration 1 and Iteration 2 documents. 

## 4. Reformatting/ Validating Sets
This section reformats the train/dev/test sets into a format ready for DeepSpeech. This means the first column printed to the csv file needs to be the file name, and there can only be three columns. We do this by setting the DataFrame index as the file name before we write to the file. It also checks to ensure that you didn't mess up and lose any data while splitting.

## 5. Saving Data
This section is sensitive. You need to make sure you have this commented out when developing the datasets. You do not want to accidentally overwrite any prior splits. When you are ready, rename the files in this section and save your data splits. 




