The CCCC System allows you to build your own container environment in order to develop analytic code to run on your dummy data. This container, along with your analytic code, is then packaged up and run by the CCCC data custodians on actual data.

This page describes how to:
- build the initial template container, 
- add R or Python packages to your container if needed and rebuild your container 


In BOTH circumstances you need to:
1. Ensure that Docker is running.
  - To do this, open the Docker Desktop application. You will see that Docker is starting.
  - Once started, you should see the following icon in your task bar (a little ship with an exclamation mark): 
![image](https://github.com/CovidCritical/UserManual/assets/43591756/75a5c989-a121-44f5-b29b-a63c19f96c9c)

2. Open VS Studio Code and open up the folder linked to your CCCC repository.



# FIRST TIME RUNNING YOUR container
The first time you open your repository, you will need to do the following steps to build your container. It is worth nothing that every time you build a container (i.e.: initial build and/or build after adding new packages) it might take some time. After the initial build, you will be able to quickly launch the container as it has already been built!

The following steps are done in VS Studio Code.

To build your container:

1. Open a terminal

2. Type << docker compose up >> and press enter

  You will now see your container and image being built! The first time you do this it will take a while.

3. Once built, open your internet browser and type in << localhost/lab >>. If this address does not work:

  - Go to your Docker desktop, and click on "containers". 

  - You should see "template-container". 

  - If you press the down arrow, you will see your container and the "Port" - simply click on the port-hyperlink and it will open a web-browser automatically  

4. Once your browser is open, you will be asked to type in a password; it is: password 

5. You will now see a classic Jupyter Notebook interface where you can start creating your analytic code. See [## LINK TO HOW TO]


**_==VIDEO_**

***

# ADDING PACKAGES TO YOUR ENVIRONMENT

Open the requirements.txt file
Add the name of your package and version number as listed in Conda
SAVE all
You will now need to rebuild your environment – go to your terminal and enter in the following command docker-compose up –build
This will install the new packages and load your environment
You can now open your local host in your browser by typing in << localhost/lab >> NB. if the address does not work, go to your Docker desktop, and click on "containers". You should see "template-container". If you press the down arrow you will see your container and the "Port" - simply click this and it will open a web-browser automatically


BUILD YOUR ANAYSIS CODE:
Open a terminal

If you have added new requirements to your container, you will need to rebuild your container. Type in << docker-compose up --build >> into the terminal and press enter If you have not added any new requirements, you do NOT need to rebuild your container. Type in << docker-compose up >> into the terminal and press enter

Once your contaner has been built; type in localhost:8888 in your browser

Type in the password: password

Navigate to ProjectData/Code and create a analysis notebook

NB. You dummy data will be saved in the "input" folder. When saving outputs, save them in the "Output" folder depending on their sensitivity.

Save your files
To exit to go your terminal and press Ctrl-C