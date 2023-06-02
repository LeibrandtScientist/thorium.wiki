# Setting Up Python
1. Download Python ver 3.10 using the Microsoft Store 
2. Download Visual Studio Code for Windows to use as the compiler

***

# Setting Up a Virtual Environment 
1. Go to Command Prompt
2. cd C:\Users\ComputerName
3. python -m venv .venv/code
Venv is the virtual environment
4. Go to environment variables 
5. Advanced -> Environment Variables -> Under User Variables select New -> Variable Value = filepath(ex. C:\Users\ComputerName\.venv\code3\Scripts\activate) and  set Variable Name = code3
User can now enter terminal and now type in %code3% to access the virtual environment  

***


# Installing LabRAD
1. Make Environment Variables
2. New System Variable With Name PYTHONPATH and value = \Users\ComputerName\code
3. Make new environment variables with names and values as shown in the table below. 

Name, Value 
* LABRADNODE, ComputerName
* LABRADPASSWORD, lab
* LABRADHOST, localhost
* LABRAD_TLS, off
* LABRAD_TLS_PORT, 7643
* LABRAD_TLS_REQUIRED, off

## Install Java
1. Install java on java.com/en/download/ and don't change the destination of the download

## Setting Up Python Environment on VStudio
### Terminal Commands 
1. %code3% in terminal 
2.pip install pylabrad in the venv
3. pip install twisted in the venv

***

1. Install Python Extension
2. Search in file -> preferences -> settings "venv"
3. Put a path to a venv folder 
3. Click on the bottom right and select code 3
4. Open up the explorer in the complier and choose the current file so that the modules are imported correctly

***
# How to run LABRAD
1. scalabrad -> bin -> select the labored batch file
2. Run it on a cmd prompt -> allow access
3. Scalabrad web server -> bm -> batch file run that path on the command prompt
4. Install Chromium from the shared drive

***

# To access the LabRAD Web interface 
1. Enter "localhost:7667" into browser
2. Login, both username and password are no character(blank)


***


# Setting Up Github
1. Go to desktop.github.com to install
UserName = Leibrandt Scientist
password = NVc3nt3r
2. Configure Git using the username and password above, and use the email thorium.throwaway@gmail.com
3. Go to Users\ComputerName and create a new folder called code
3. Clone a repository from the throwaway account
4. > Repository titled "thorium" when logging into the GitHub online 
5. > Copy and paste the link to the repository
6. > set filepath User\ComputerName\code\thorium 
7. > Fetch origin
