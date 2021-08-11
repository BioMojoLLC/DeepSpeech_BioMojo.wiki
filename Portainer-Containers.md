# Overview

This is a Quick Guide providing a list of steps to get started working in a Containerized Virtual Environment on the Biomojo Server. These are just the steps Jacob and I followed, there are other ways to configure the settings for different purposes. 

## 1. Connect to the Server
The server has a public IP address that is accessible by anyone with an internet connection. All a person has to do to access the server's GUI is plug in the address and port to connect to. 

* In your browser, enter the following address: [removed, check the drive documentation]
* You will then see the login screen. Enter the login information and proceed
* You will then see the working group called local, click that to enter. You are now ready to set up your own container environment

## 2. Create a Container
1. In the **Containers** tab.
2. Click on **digits-379474947-0** or any of the containers we made.
3. At the top of the page, click **Duplicate/Edit**.
4. Change the name of the Container to something unique.
5. You can change the image tag to ```deepspeech_v1:latest``` to access training data and a fully set up virtual environment from Summer 2021.
6. Under **Network ports configuration**, change the the host and container ports to a port that is not in use by another container.
7. Under **Actions**, click **Deploy the container**.
8. Assuming no errors occur, your container should deploy successfully.

(Note: _The documentation for [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) expects that you have set up your container like this.)

## 3. Enter the Console
* There are two ways to enter the console of a container:
    1. Under **Quick Actions** click the ```>_``` icon
    2. Click your container's name, then click the button labeled **Console**

* Make sure the selected **Command** is ```/bin/bash``` and you are good to go! Click **Connect**
* You should now see the Container's console. See [Virtual Environment Setup](https://github.com/BioMojoLLC/DeepSpeech_BioMojo/wiki/Virtual-Environment-Setup) to start working!