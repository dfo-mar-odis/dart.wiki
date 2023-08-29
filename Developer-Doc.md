# Prerequisite Knowledge
* Django
* Python  
* HTML
* HTMX

[Application Layout](Developer-Doc---Application-Layout)  
[Database Models](Developer-Doc---Database-Models)  
[Fixture/Default Database Data](Developer-Doc-‐-BioChem-Fixture-Data)  

# File Loading
For Events (loaded from Elog .log files) and CTD data (loaded from SeaBird .BTL files), DART has the user point to a specified directory where the files exist. This is known as a DataFileDirectory object. The Events and CTD pages each make a call to `get_file(type)` specifying the type of file to be loaded. The call is passed to Django where the URL is located and the get_files() method in the utils.py file is called. The function finds the DataFileDirectory for a specified directory, then locates all attached DataFile objects and returns them to the calling webpage.

For details on loading sample data see [Sample Data Loading](sample-data-loading)

# Error Reporting
DART uses an Error table in the database to track errors during the file loading and validation process. Ideally errors are attached to a DataFile object so that later on an error can be tracked back to a specific file where it can be corrected before reloading the file. The drawback of this method is that not *all* errors can be linked directly to a DataFile object. Sometimes only a file name can be acquired during the load/validation process, such as with Samples.  

Errors can be downloaded as part of an errors.csv file.

# Templates and VueJS
In Django html files are used as 'templates' to describe how a web page should look. Django has its own handy templating language that allows a developer to run python functions and/or display variables on a web page. Django will pays variables to a web page, often in an array known as the 'context' or as an object described by a model in the models.py file. DART uses a JavaScript library called VueJS for most page functionality, behaviour and client side processing.
## Django template language
To run a Django template *function* `{% %}` is used e.g `{% url 'core:event_summary_report' object.id %}`. In this function Django's reverse url function is being called with two arguments. The first is the string 'core:event_summary_report' a url label that can be found in the core/urls.py file. The second argument is the object.id. The object depends on the view, in the core/views.py file, calling this template, but all objects will have an auto generated ID that **isn't** explicitly defined in the objects model, found in the core/models.py file.  

Django variables can be printed directly in a web page buy using `{{ }}` on the appropriate variable. For example `{{ object.id }}` would print the id of the object passed to the template from the Django view.

## VueJS language
VueJS is primarily JavaScript, but provides extreme dynamic control over over web content. When using VueJS DART will override the standard VueJS way of displaying variables with `{{ }}` because it conflicts with how Django presents variables. Instead VueJS will use `${ }` to print content to a page.