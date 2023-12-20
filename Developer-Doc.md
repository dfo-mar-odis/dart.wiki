# Prerequisite Knowledge
* [Django](https://www.djangoproject.com/)
* [Python](https://www.python.org/)  
* HTML
* [HTMX](https://htmx.org/)

[Application Layout](Developer-Doc-%u2010-Application-Layout)  
[Database Models](Developer-Doc ‐ Database-Models)  
[Fixture/Default Database Data](Developer-Doc-‐-BioChem-Fixture-Data)  

# File Loading
Where possible the user can open a file dialog through any browsers standard file input to select individual files. Files are typically process through the use of parsers that reside in the `dart2/core/parsers/` directory. 

DART has the easygui package that does allow for a file/directory selection dialog to be shown to the user from the python side if there is a requirement for the user to select a directory to access files. An example is when the user is asked to enter the directory where BTL/ROS files exist. The user can either copy the directory address into the text field on the Mission Samples page or they can use the 'choose dir' button. Using a web browser based file dialog is faster and much more dependable.

Forms that require uploading files should contain the `enctype="multipart/form-data"` attribute or `hx-encoding="multipart/form-data"` if using an HTMX form

## Elog
Elog files are loaded though the `dart2/core/parsers/elog.py` module that will break a log file into messages, add instruments/stations to the local database and then pull out required elements based on the core.models.ElogConfig settings. These settings can be overridden by supplying a DefaultElogConfiguration.json file in the `dart2/settings/` directory.

## CTD
For CTD data (loaded from SeaBird .BTL files), DART has the user point to a specified directory where the files exist. The .BTL files often have a complementary .ROS files that contains sensor data used to populate the SampleType table if the .ROS file exists. Because of the complex relationship between a .BTL and .ROS file the files cannot be easily uploaded using the standard browser file input dialog. Bottle files are processed by the `dart2/core/parsers/ctd.py` module that will create core.models.SampleType objects that get combined with a core.models.Bottle objects to create a key to find core.model.Sample objects that represent data of a type (SampleType) for a given bottle.

## Discrete Data
Discrete data refers to data loaded from a csv or excel file that contains a column representing a sample/bottle ID and a column that represents a numeric value. Comments and Data Quality flags are optional elements of a Discrete data type for a sample. Discrete data is processed using the general `dart2/core/parsers/SampleParser.py` module that contains methods for locating header data as well as producing Pandas dataframes from the csv or xls files. Once a SampleType has been created and a file supplied a user can create a file configuration (core.models.SampleTypeConfig) that will describe how the sample parser should read data. The configs are saved in the database where they can be reused if a file of the same type is discovered in the future.

For details on loading sample data see [Sample Data Loading](sample-data-loading)

## Plankton Data
Plankton data for either Phytoplankton or Zooplankton is loaded using the `dart2/core/parsers/PlanktonParser.py` module. Phytoplankton is associated with bottles linked to CTD events. Whereas Zooplankton is associated with bottles linked to RingNet events.

# Error Reporting
DART uses sever error tables in the database to track errors during the file loading and validation process. Ideally file errors are attached to a file name using the core.models.FileError table so later on an error can be tracked back to a specific file where it can be corrected before reloading the data. The drawback of this method is that not *all* errors can be linked directly to a file. Events can be individually created by hand, rather than by bulk from an elog file, so core.models.ValidationError objects are attached to an event. More general application level errors should be attached to a core.models.Error object that links the error to the mission the error occurred within.

Errors can be downloaded as part of an errors.csv file acquired using the Downloadable reports feature.
