Though there are some concepts hold the same across all trace formats we've encountered, there are an always plenty of domain-specific details to a given expertise area that defy standard treatment.

While this is WIP, in trace-viewer, we distinguish between "core" pieces, which are domain-neutral and belong in `trace_viewer/tracing` and domain-specific pieces, which we are trying to move to `trace_viewer/extras`. As such, core/ has a variety of extension points that then extras/ pulls in.

*WIP*: The `extras/` folder is a work in progress. Patches welcome to move non-core pieces out from trace_viewer into extras.

# Importers
TraceViewer is not tied to one specific trace file format: everyone has their own ideal way for getting performance data, storing it, and eventually getting it into the HTML file for viewing. And, since trace-viewer tries to be able to view traces from multiple systems all together, it may not even be possible to get traces into a single file format. Thats fine, as we see it.

The main unit of extension here is the Importer object, `tracing/importer/importer.html`. To teach trace viewer about a new file format, subclass that importer, then hook it up to `default_importers.html`. Voila, you have the beginnings 

When you call TraceModel.import, you pass array of objects. We then run over this array one at a time, then walk through the registered importers looking for one that `.canHandle` that trace. Once it is found, we assign that trace to the importer.

Because some trace formats are container formats, we support sub-traces, where an importer does a bit of processing, then yields another trace that needs more importing. This is, for instance, how we import gzip files.

# Object Views
In Chrome, some of our traces have a complex and massive JSON dump from our graphics subsystem that, when
interpreted exactly the right way, let us reconstruct a view of the page just from the trace. To enable this and other similar use cases, we distinguish between the core of tracing, the `trace_viewer/tracing/` folder, and addons, the items in `trace_viewer/cc` and other similar directories.

There are two extension points that make this possible:
- We allow subtypes to be registered for ObjectSnapshots and ObjectInstances. This way you can build up a domain-specific model of the trace instead of having to parse the trace yourself after the fact. See `cc/layer_tree_host_impl.html` for an example.

- We allow custom viewer objects to be registered for Snapshots and Instances. When a user clicks on one, we look for a viewer and use that object instead. See `cc/layer_tree_host_impl_view.html` as an example.


# Slice Views
Slices and the view for Slices can be overridden in a similar way to Objects, to provide a completely
domain specific visualization of a particular type of slice. Look for SliceView.register and Slice.register for examples.

# Title customization
We have a quirky extension point for customizing how a slice displays in a track. Sometimes, people want to have a slice in the model with "Foo" as its name, but then be displayed using some custom function over its contents. To do this, register a Slice subtype for the "Foo" title and then in that subtype, override the displayTitle property. This will show up in how the SliceTrack displays the slice but not affect analysis and grouping.