
# Views and Forms and URLs
A view refers to a full web page, it is the entry point to put all elements (title, menu bar, forms, etc) onto the page, they often inherit from the dart.views.py generic templates with the HTML templates located in the dart/templates (not dart/dart/templates/) directory. HTML templates all extend the dart/templates/base.html template which is where JavaScript and CSS libraries are loaded.

Once loaded Forms, individual components on a page, can be manipulated with their self contained 'form_xxx.py' class. There are several ways to develop and work with forms, unfortunately a combination of methods is often required depending on the forms function and complexity.

For the most part, DART developers should attempt to use Django Crispy Forms, which builds on standard 'Django forms' to programmatically create form objects. This is the easiest way to be able to track down, modify and test functionality programmatically with python. Designing forms with Django Forms/Crispy Forms has the drawback that it is very verbose and a developer requires an ability to visualize how a form should look while writing code for the form because of how disconnected features are. This is the easiest way though for loading drop down menus with predefined database values, which is more difficult to do in HTML templates.

HTML templates are used to write forms almost entirely in HTML, which creates an easier visualization of how a form looks in HTML, but this method means there are lots of strings, especially HTML tag IDs and urls, that get entered multiple times. It creates a hazard where an url or tag ID can be changed and all instances of the string become very hard to track down when this creates issues. It also requires a lot of duplicate and boilerplate code where as using Django forms a base form can be created and then extended, like the core.forms.CardForm and core.forms.CollapsableCardForm, to vastly reduce boilerplate code.

URLs in Django are typically located in an apps urls.py module (`core/urls.py`), which is called and loaded into the main apps urls.py (`dart2/urls.py`). This makes it easy to track down the method a request is made to. In an HTML template there might be an element listed as `hx-get="{% url 'core:list_some_data' mission.pk %}"` which means the element is making a GET request to the url mapped to `list_some_data` passing in the mission.pk value as a parameter and the url mapping can be found in the `core/urls.py` module.

Because DART makes use of HTMX to dynamically swap objects on to a webpage it uses a lot of URLs, which becomes unmanageable when all are located in one file. To solve the issue, urls appear at the bottom of each major form/view module (i.e `core/views_mission_sample.py`). This makes it much easier to quickly add new URLs and the functions they refer to and logically breaks functions up to the modules responsible for those functions, but also makes it more difficult to track down the form/view a URL path is located in. To resolve this, URL 'names' should be prefixed with an indicator of where to find the url/function. 

## Mission Settings
Purpose: Create/update a mission  
Models: core.models.Mission  
Entry point: core.views.py  
Forms: core.form_mission_settings.py

## Mission Event
Purpose: Create/update events, import events from Elog/FixStationTemplate or manually create events  
Models: core.models.Event, core.models.Action
Entry point: core.views_mission_event.py  
Forms: core.form_event_details.py  

## Mission Samples
Purpose: Create/update/import Mission Samples and Sensors  
Models: core.models.MissionSampleType, core.models.Sample, core.models.Bottle, core.models.DiscreteSampleValue  
Entry point: core.views_mission_sample.py  
Forms: core.form_btl_load.py, core.form_mision_sample_type.py, core.form_sample_type_config.py (among others)  

### Bottle Loading (BTL)
### Discrete Sample Loading
### Biochem Uploading
## Mission Plankton