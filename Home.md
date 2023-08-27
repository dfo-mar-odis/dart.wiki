# DART (DFO At-sea Reporting Template)
DART is intended to two main purposes. The first is to facilitate linking data collected from CTD cast, event information and link it to sample processing for real-time at-sea reporting. The second is to facilitate quality control and marshaling of data into the national BIOChem database.

In regards to the first part, DART has a need to be setup as a standalone instance on a sea-going machine, with access to Elog log files, CTD BTL files and various sample files (Eg. Salt, Oxygen and Chlorophyll). Users can start the application as a standalone server using the python based Daphne server with SQLlite as a back-end database. The application web forms can be accessed for data loading in a web browser over a localhost.

In regards to the second part, DART should have the ability to be linked to a more robust Apache server, MySQL database setup, but could be run as a standalone instance if more robust infrastructure isn't available.

# Documentation
* [Developer Documentation](Developer-Doc)  
* [User Documentation](User-Doc)

# Requirements
* Python 3.10+
* Git

# Installation
1. Before installation you must have Python 3.10 and [Git](https://git-scm.com/) installed.

## Windows
1. Open a windows file explorer and navigate to the directory you wish to install DART
1. In the address bar, where the current working directory is specified, type `cmd`
1. In the command window type `git clone http://github.com/upsonp/dart`
1. When the application has been checked out, close the command window and open the new dart/ directory
1. double click the start_dart.bat file. 

The first time running may take several minutes. When you see `Listening on TCP address 127.0.0.1:8000` in the command window, open a web browser and enter localhost:8000 in the address bar.

To stop the server close the command window

# Settings
Modify the .env file to set your own secret key as well as to point dart to the oracle database where BioChem staging tables will be located. If not creating BioChem staging tables this is unnecessary.

# Starting DART

There are two options for starting the application. 

The first is to use the start_dart.bat file. Given an internet connection this will download any updates for the application from the Github repository, will install new python libraries, acquire new static files, update the DART local database models and finally start the server. Open a web browser and enter localhost:8000 in the address bar.

The second method is to use the server.bat file. This method will work when no internet connection is available, but the application must have been first setup using the start_dart.bat method.