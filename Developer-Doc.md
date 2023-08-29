# HTMX
Dart 2 makes use of the [HTMX API](https://htmx.org/) to call python functions and replace HTML elements on a page with HTML returned from the python function. This documentation will describe HTMX patterns for how Dart 2 implements function calls, but will not go into depth on how to use HTMX.

## HTMX - Load/Save Pattern
Supposing the user clicks a button that requires some operation to be preformed by the webserver that may take time. It is important to give the user some feedback to indicate something is happening. Dart 2 uses a save/load alert pattern. The button is clicked normally triggering a `hx-get` request. The request returns an alert element that on load fires a `hx-post` request, normally to the same url. The alert then replaces itself with the results of the `hx-post`.

For example, the following HTML renders a button on the page:

```HTML
<button class="btn btn-primary btn-sm" name="add_sample" hx-get="/en/core/sample_config/hx/new/" hx-target="#div_id_sample_type_holder"><!--?xml version="1.0" ?-->
<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-plus-square" viewBox="0 0 16 16">  
	<path d="M14 1a1 1 0 0 1 1 1v12a1 1 0 0 1-1 1H2a1 1 0 0 1-1-1V2a1 1 0 0 1 1-1h12zM2 0a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V2a2 2 0 0 0-2-2H2z"></path>
	<path d="M8 4a.5.5 0 0 1 .5.5v3h3a.5.5 0 0 1 0 1h-3v3a.5.5 0 0 1-1 0v-3h-3a.5.5 0 0 1 0-1h3v-3A.5.5 0 0 1 8 4z"></path>
</svg>
</button>
```
The button:  

![image](https://github.com/upsonp/dart2/assets/3355126/70b508fd-00ff-4e72-8507-8ef82a24ee78)  

Clicking the button will submit a `hx-get` request to "/en/core/sample_config/hx/new/" and call the following python code:

```python        
def new_sample_config(request, **kwargs):
    if request.method == "GET":

        if 'sample_type' in request.GET:
            sample_type = int(request.GET['sample_type']) if request.GET['sample_type'] else 0
            soup = get_sample_config_form(request, sample_type, **kwargs)
            return HttpResponse(soup)

        # return a loading alert that calls this methods post request
        url = reverse_lazy("core:new_sample_config")

        attrs = {
            'id': "div_id_loaded_sample_type_message",
            'message': _("Loading"),
            'alert_type': 'info',
            'hx_post': url,
            'hx_target': "#div_id_sample_type_holder"
        }
        soup = forms.SaveLoadComponent(**attrs)

        return HttpResponse(soup)
    elif request.method == "POST":
        ....
```

which returns the following HTML:
```HTML
<div hx-post="/en/core/sample_config/hx/new/" hx-target="#div_id_sample_type_holder" hx-trigger="load" id="div_id_loaded_sample_type_message">
    <div class="alert alert-info mt-2">
        Loading
        <div class="progress">
            <div class="progress-bar progress-bar-striped progress-bar-animated" role="progressbar" style="width: 100%"></div>
        </div>
    </div>
</div>
```

which is displayed to the user as:
![image](https://github.com/upsonp/dart2/assets/3355126/923f640f-0cbd-4050-ac65-ed7bb85cff21)

Once the load dialog is visible on the page a `hx-post` request is made to the "/en/core/sample_config/hx/new/" url submitting details that are on the page. At that point the details are processed and the post request will return html to replace the load dialog.

```python
def new_sample_config(request, **kwargs):
    if request.method == "GET":
        ...
    elif request.method == "POST":

        if 'sample_file' not in request.FILES:
            soup = BeautifulSoup('<div id="div_id_sample_type_holder"></div>', 'html.parser')

            div = soup.new_tag('div')
            div.attrs['class'] = 'alert alert-warning mt-2'
            div.string = _("File is required before adding sample")
            soup.find(id="div_id_sample_type_holder").append(div)
            return HttpResponse(soup)

        file = request.FILES['sample_file']
        file_name, file_type, data = process_file(file)

        if 'config_id' in kwargs:
            config = models.SampleTypeConfig.objects.get(pk=kwargs['config_id'])
            tab, skip, field_choices = get_headers(data, config.file_type, config.tab, config.skip)
            sample_config_form = forms.SampleTypeConfigForm(instance=config, field_choices=field_choices)
        else:
            tab = int(request.POST['tab']) if 'tab' in request.POST else 0
            skip = int(request.POST['skip']) if 'skip' in request.POST else -1

            tab, skip, field_choices = get_headers(data, file_type, tab, skip)
            file_initial = {"file_type": file_type, "skip": skip, "tab": tab}
            if 'sample_type' in kwargs:
                file_initial['sample_type'] = kwargs['sample_type']
            sample_config_form = forms.SampleTypeConfigForm(initial=file_initial, field_choices=field_choices)

        html = render_crispy_form(sample_config_form)
        return HttpResponse(html)
```

## HTMX error
If an htmx request returns none due to an error/exception that occurs in the python code the dart2/templates/base.html contains some JavaScript that will replace the element making the htmx call with an alert indicating an unexpected issue occurred and the user should check the error.log file