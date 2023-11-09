
# Views and Forms and URLs
URLs in django are typically located in an apps urls.py module (`core/urls.py`), which is called and loaded into the main apps urls.py (`dart2/urls.py` DARTs case). This makes it easy to track down the method a request is made to. In an HTML template there might be an element listed as `hx-get="{% url 'core:list_some_data' mission.pk %}"` which means the element is making a GET request to the url mapped to `list_some_data` passing in the mission.pk values as a parameter and the url mapping can be found in the `core/urls.py` module.

Because DART makes use of HTMX to dynamically swap objects on to a webpage it uses a lot of URLs, which becomes unmanageable when all are located in one file. To solve the issue, urls appear at the bottom of each major form/view module (i.e `core/views_mission_sample.py`). This makes it much easier to quickly add new URLs and the functions they refer to and logically breaks functions up to the modules responsible for those functions, but also makes it more difficult to track down the form/view a URL path is located in. To resovle this, URL 'names' should be prefixed with an indicator of where to find the url/function. 

## Mission Settings
## Mission Elog
## Mission Samples
### Bottle Loading (BTL)
### Discrete Sample Loading
### Biochem Uploading
## Mission Plankton