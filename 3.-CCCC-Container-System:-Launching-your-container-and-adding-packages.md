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



# Launching your container
In order to edit and run your code, you will need to launch your container and develop your code within the container environment. All of this will be saved within your container.
The base environment, the [Jupyter Notebook Data Science Stack](https://quay.io/repository/jupyter/datascience-notebook), comes with large number of built in data science packages used in Python and R. However, you may want to use a specific package in your analysis that does not come standard (*see below*). 

The following steps are done in VS Studio Code. 

To build your container:

1. Open a terminal

2. Type << docker compose up >> and press enter

    * You will now see your container and image being built! The first time you do this it will take a while.

3. Once built, open your internet browser and type in << localhost/lab >>. If this address does not work:

    - Go to your Docker desktop, and click on "containers". 

    - You should see "template-container". 

    - If you press the down arrow, you will see your container and the "Port" - simply click on the port-hyperlink and it will open a web-browser automatically  

4. Once your browser is open, you will be asked to type in a password; it is: password 

5. You will now see a classic Jupyter Notebook interface where you can start creating your analytic code. See [## LINK TO HOW TO]

6. To shut down the container, go your terminal in VS Studio Code and press Ctrl-C

> [!Note]
> It is worth nothing that every time you **build** a container (i.e.: initial build and/or build after adding new packages) it might take some time. After the initial build, you will be able to quickly launch the container as it has already been built!


***

# Adding packages to your container environment
You are able to add packages to your environment (much like you would through R Studio or Anaconda) by specifying which package and the version you need installed within the requirements.txt file.

> [!Tip]
> Before you can add new packages to your container, you need to make sure it is not running. If it is, be sure you have saved all your work, shut down the browser tab. Then go to your terminal in VS Studio Code and press Ctrl-C.

The following steps are done in VS Studio Code.

1. Open the requirements.txt file
2. Add the name of your package and version number as listed in [Conda](https://anaconda.org/anaconda/repo) in the following format
    - package=version
    - for example: r-nimble=1.1.0
    - Each file needs to be on a new line
3. Go to File > Save all

Now that you have specified the packages you need, you will now need to rebuild your environment!
1. Go to your terminal and enter in the following command << docker-compose up –build >> 
    - This will install the new packages and load your environment
2. You can now open your local host in your browser by typing in << localhost/lab >>. If this address does not work:

    - Go to your Docker desktop, and click on "containers". 

    - You should see "template-container". 

    - If you press the down arrow, you will see your container and the "Port" - simply click on the port-hyperlink and it will open a web-browser automatically  

4. You will be asked to type in a password; it is: password 

5. You will now see a classic Jupyter Notebook interface where you can start creating your analytic code. See [## LINK TO HOW TO]

6. To shut down the container, go your terminal in VS Studio Code and press Ctrl-C

>[!NOTE]
> The container build may throw up an error due to package incompatibilities with built in packages. You will need to problem shoot much like you would on local environments (e.g. in R Studio or Anaconda). Unfortunately, we are unable to offer support to do this.



***

# How to Video

**_==VIDEO_**