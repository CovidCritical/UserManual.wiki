When you are approved for a project, you will be invited to your own CCCC Container System GitHub repository. The email will come from GitHub.
To access the repository, click on the link in the email. You can then clone the repository to your local machine, much like any other GitHub repository.

The repository contains all the code needed to build your own analysis code to be used with the CCCC dummy data.

The repository allows you to:

* Modify your environment (add Py or R packages) needed to develop your analysis code
* Develop your code using Jupyter Data Science Notebooks
* Save your container and share it with the CCCC group to run on actual data


## REPOSITORY OVERVIEW
Within your repository there are the following files:

### Project Data

This folder contains all your analytic code, data and outputs. **ALL FILES IN THIS FOLDER MUST BE EDITED VIA YOUR CONTAINER. <ins>DO NOT <\ins> EDIT ANY FILES IN THIS FOLDER VIA VS STUDIO**. Instructions on how to launch your container and edit the code are below.

There are a number of folders and files in the ProjectData folder:

1. A: "Code" Folder: This is where you need to store all of your analytic code.

1. B: "CodeRunOrder.ipynb" File: this is a Python Notebook that provides the order in which to run all your code files. This is what the data custodians will run in order to run your code on real data. You MUST follow the instructions provided in the notebook to ensure that your notebooks run in the correct order.

2. "Input" Folder: This is where you must upload your DUMMY DATA. When uploading your dummy data, **<ins>DO NOT <\ins>** change the name of the dummy data files. Do NOT store any other files in this folder as this folder will not be pushed to GitHub.

3. "Output" Folder: This is where you will store your outputs. It contains two folders, sensitive and non-sensitive:

3. A: "Sensitive" Folder: This is where you can store any intermediate files you have been required to create as part of your analysis that would be considered SENSITIVE and not appropriate for public viewing (e.g.: publication, govt reports etc.) Anything in this folder will not be pushed to GitHub.

3. B: "NonSensitive" Folder: This is where you can store any output files that are appropriate for public viewing (e.g.: publication, govt reports etc.) After running your analysis on real data, everything in this folder will be checked by the data custodian before being released to you.

4. ".dockerignore" File: **<ins>DO NOT <\ins>* edit this file. It prevents sensitive information from being shared.

5. "Dockerfile" File: **<ins>DO NOT <\ins>* edit this file. It prevents sensitive information from being shared.

6. "compose.yml" File: **<ins>DO NOT <\ins>* edit this file. This is the code to build your container.

7. ".dockerignore" File: **<ins>DO NOT <\ins>* edit this file. This is the code to build your container.

8. "requirements.txt" File: This is where you can specify the R and Python packages you need in your container. This is read by the DockerFile and used to build your specific container.







FIRST TIME RUNNING YOUR container
 Open a terminal
 Type << docker compose up >> and press enter
 You will now see your container and image being built! The first time you do this it will take a while.
 Once built, open your browser and type in << localhost/lab >>
 NB. if the address does not work, go to your Docker desktop, and click on "containers". You should see "template-container". 
 If you press the down arrow you will see your container and the "Port" - simply click this and it will open a web-browser automatically  
 You will be asked to type in a password; it is << password >>
BUILDING YOUR ENVIRONMENT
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