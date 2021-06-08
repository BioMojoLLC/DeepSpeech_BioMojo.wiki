# Overview

This is a Quick Guide providing a list of steps to get started working in a Containerized Virtual Environment on the Biomojo Server. These are just the steps Jacob and I followed, there are other ways to configure the settings for different purposes. 

## 1. Connect to the Server
The server has a public IP address that is accessible by anyone with an internet connection. All a person has to do to access the server's GUI is plug in the address and port to connect to. 

* In your browser, enter the following address: ```173.95.214.78:9000```
* You will then see the login screen. Enter the login information and proceed
* You will then see the working group called local, click that to enter. You are now ready to set up your own container environment

## 2. Images
Once in the local group, you can create a container. Before doing so, you need to specify the image you want to work with. This can be thought of as the operating system and previously saved environment "state". 

* Under the "Images" tab, copy the tag of the image you wish to use
* We use the Image Tag: ``` nvcr.io/nvidia/cuda:11.0-runtime-ubuntu20.04 ```

(Note: _The documentation for [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) begins with a container using the above Image._)

## 3. Create a Container
1. Select "Add Container"
2. Provide a descriptive name for the work you will do within the container
3. Image: Provide the tag for the image you want to use. Jacob and I use ``` nvcr.io/nvidia/cuda:11.0-runtime-ubuntu20.04 ```
4. In the **Advanced Container Settings**, under **Command & Logging** -> **Command**, enter: ```/bin/bash```
5. Working Dir: ```/workspace```
6. Console: tick either TTY, Interactive, or Interactive/TTY. We use Interactive
7. Driver: select json-file
8. Under **Restart Policy**, select Always
9. Click **Deploy Container** to finish
10. Check under the "Containers" tab to see that your container says it's running. 

## 4. Enter the Console
* There are two ways to enter the console of a container:
    1. Under **Quick Actions** click the ```>_``` icon
    2. Click your container's name, then click the button labeled **Console**

* Make sure the selected **Command** is ```/bin/bash``` and you are good to go! Click **Connect**
* You should now see the Container's console. See [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) to start working!