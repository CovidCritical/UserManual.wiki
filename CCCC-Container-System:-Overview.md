When you are approved for a project, you will be invited to your own CCCC Container System GitHub repository. The email will come from GitHub.
To access the repository, click on the link in the email. You can then clone the repository to your local machine, much like any other GitHub repository.

The repository contains all the code needed to build your own analysis code to be used with the CCCC dummy data.

The repository allows you to:

* Modify your environment (add Py or R packages) needed to develop your analysis code
* Develop your code using Jupyter Data Science Notebooks
* Save your container and share it with the CCCC group to run on actual data


## REPOSITORY OVERVIEW
Within your repository there are the following files:

***

### Project Data

This folder contains all your analytic code, data and outputs. **ALL FILES IN THIS FOLDER MUST BE EDITED VIA YOUR CONTAINER. **<ins>DO NOT** EDIT ANY FILES IN THIS FOLDER VIA VS STUDIO**. Instructions on how to launch your container and edit the code are below.

There are a number of folders and files in the ProjectData folder:

- *Code* Folder: This is where you need to store all of your analytic code.

- Code > *CodeRunOrder.ipynb* File: this is a Python Notebook that provides the order in which to run all your code files. This is what the data custodians will run in order to run your code on real data. You MUST follow the instructions provided in the notebook to ensure that your notebooks run in the correct order.

- *Input* Folder: This is where you must upload your DUMMY DATA. When uploading your dummy data, **<ins>DO NOT** change the name of the dummy data files. Do NOT store any other files in this folder as this folder will not be pushed to GitHub.

- *Output* Folder: This is where you will store your outputs. It contains two folders, sensitive and non-sensitive:

- Output > *Sensitive* Folder: This is where you can store any intermediate files you have been required to create as part of your analysis that would be considered SENSITIVE and not appropriate for public viewing (e.g.: publication, govt reports etc.) Anything in this folder will not be pushed to GitHub.

- *NonSensitive* Folder: This is where you can store any output files that are appropriate for public viewing (e.g.: publication, govt reports etc.) After running your analysis on real data, everything in this folder will be checked by the data custodian before being released to you.

***

### **requirements.txt** File
**<ins>DO NOT** change the name of this file.
This is where you can specify the R and Python packages you need in your container. This file is read by the DockerFile and used to build your specific container.
Instructions on how to add packages to your container are below.


***

### Other files outside the Project Data folder
You will see the following files:
- .dockerignore

- .gitigniore

- Dockerfile

- compose.yml

**<ins>DO NOT** edit or delete these files. These files are used to build your container and to prevent sensitive information from being shared.

