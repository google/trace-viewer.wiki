# Making standalone HTML files

If you have a trace file that you want to turn into a html file with a viewer then:

```
sys.path.append(path_to_trace_viewer_repo)
from trace_viewer.build import trace2html
with open('my_trace.html', 'w') as new_file:
   trace2html.WriteHTMLForTracesToFile(['my_trace.json'], new_file)
```

This will produce a standalone trace viewer with my_trace packed inside.

# Embedding Trace Viewer: Easy Way
Running `$TRACE_VIEWER/vulcanize_trace_viewer` will create `bin/trace_viewer.html`. That file has all the js, css and html-templates that you need for a standalone trace viewer instance.

In your code, `<link rel="import" href="trace_viewer.html">`. Then, if you just want to view a file and move on with life, do this:

    var viewer = new tracing.TraceViewer('some_url_to_a_file_to_view');
    document.body.appendChild(viewer);

Internally, the TraceViewer class will XHR to the provided URL, fetch it, and then create a viewer for it.

# Embedding Trace Viewer: Lower-level
If you want to do more than just fetch-and-view a trace, you can drop to a slightly more explicit model and view api for trace-viewing. TraceViewer is just a blob of glue code that does an XHR, then creates a TraceModel object from the fetched data, and then displays that model using a TimelineView. You can use TraceModel and TimelineView directly:

    var m = new tracing.TimelineModel();
    m.importTraces([trace1, trace2, ....]);
    var v = new tracing.TimelineView();
    v.model = m;

# Extending the viewer to suit your needs

Trace viewer has a bunch of extension points when you're viewing domain-specific data...

## Importers
One of the most useful extension points for tracing: trace importers. TraceViewer is not tied to one specific trace file format: everyone has their own ideal way for getting performance data. If you have your own format and you want trace_viewer to import it, then we welcome pull requests. Just make a new importer that derive from tracing/importer/importer.html and then add an import of that new file to default_importers.html.