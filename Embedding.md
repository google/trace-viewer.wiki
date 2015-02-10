# Making standalone HTML files

If you have a trace file that you want to turn into a html file with a viewer then:

```
sys.path.append(path_to_trace_viewer_repo)
from trace_viewer.build import trace2html
with open('my_trace.html', 'w') as new_file:
   trace2html.WriteHTMLForTracesToFile(['my_trace.json'], new_file)
```

This will produce a standalone trace viewer with my_trace packed inside.

# Embedding the Easy Way
Running `$TRACE_VIEWER/vulcanize_trace_viewer` will create `bin/trace_viewer_full.html`. That file has all the js, css and html-templates that you need for a standalone trace viewer instance.

In your code, `<link rel="import" href="trace_viewer_full.html">`. Then, if you just want to view a file and move on with life, do this:

    var viewer = new tv.TraceViewer('some_url_to_a_file_to_view');
    document.body.appendChild(viewer);

Internally, the TraceViewer class will XHR to the provided URL, fetch it, and then create a viewer for it.

# Using TraceModel
If you want to do more than just fetch-and-view a trace from a URL, then you want to use the TraceModel object directly:

    var m = new tv.c.TraceModel();
    m.importTraces([trace1, trace2, ....]);
    var v = new tv.TraceViewer();
    v.model = m;

Model has a variety of import options, from synchronous import to importWithProgressDialog. And, it
lets you customize the types of postprocessing to be done on the model before it is displayed by the view.

# Configs
Trace viewer has a lot of extra pieces, for domain-specific use cases. By default, trace2html and vulcanize take everything and combine them together. We call this the "full" config. Passing --help to
vulcanize or trace2html will show the current set of configs we support, which maps to 
`trace_viewer/extras/*_config.html`. Some of the other configs are smaller, leading to a more compact redistributable.

# Customizing
For more information on how to customize and extend trace viewer, see [ExtendingAndCustomizing](ExtendingAndCustomizing)

# Example
See bin/index.html for an example of using the embedding system.