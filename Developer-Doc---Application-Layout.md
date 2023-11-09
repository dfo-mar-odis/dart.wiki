# Data Loading Cycle
When loading data to a page the element (page or input) making the request should not directly call the function to load the data itself. Instead the element should make a request using hx-get (or hx-post if a file is involved) to a url that will return a core.forms.save_load_dialog() component. The component will contain an additional hx-get or hx-post call that will then call the function to request data. In the meantime a loading dialog will be displayed on the page for the user to look at (it's better than watching paint dry). Once the data has been compiled on the server, it can be sent back and swapped on to the page.

Page loads -> hx-get request is sent -> function returns loading alert -> loading alert sends hx-post request -> function returns data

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