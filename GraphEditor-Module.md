![Screenshot](https://raw.github.com/tgjones/gemini/master/doc/gemini-module-grapheditor.png)

Implements a general purpose graph / node editing UI. This module provides the UI controls - the logic
and view models are usually specific to your application, and are left to you. The FilterDesigner sample
application (in the screenshot above) is one example of how it can be used.

Although I implemented it slightly differently, I got a lot of inspiration and some ideas for the code 
from Ashley Davis's [CodeProject article](http://www.codeproject.com/Articles/182683/NetworkView-A-WPF-custom-control-for-visualizing-a).

#### Provides

* `GraphControl` control
* `ConnectorItem` control
* `BezierLine` control
* `ZoomAndPanControl` control from [this CodeProject article](http://www.codeproject.com/Articles/85603/A-WPF-custom-control-for-zooming-and-panning)

#### NuGet package

* [Gemini.Modules.GraphEditor](http://nuget.org/packages/Gemini.Modules.GraphEditor/)

#### Dependencies

* None

#### Usage

You'll need to create view models to represent:

* the graph itself
* elements
* connectors
* connections.

I suggest looking at the 
[FilterDesigner sample application](https://github.com/tgjones/gemini/tree/master/src/Gemini.Demo.FilterDesigner)
to get an idea of what's involved.