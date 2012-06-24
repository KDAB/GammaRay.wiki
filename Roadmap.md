# GammaRay Roadmap

## Release Plan

### GammaRay 1.3 - TBD

* new KJob tracker plug-in

### GammaRay 1.2 - July 2012 (Planned)

* new QStyle inspector
* new QAction inspector with shortcut conflict finder
* new QPalette editor
* introspection of QWidget paint operation using QPaintBuffer


### GammaRay 1.1 - January 2012

* plug-in system for tools
* graphical state machine viewer
* object hierarchy visualization plug-in
* MingW support
* fix unreliable attaching with MSVC
* new timer profiler plug-in
* new locale inspector plug-in
* property view/editor for non-QObject types (e.g. QGraphicsItem and many of its sub-classes)
* support more types in the property editor
* improved widget tree model
* new widget export actions (image, PDF, SVG, Designer UI file)
* new launcher UI with support for starting new processes, self-testing, and a much faster process list on Mac OSX


### GammaRay 1.0 - October 2011

First public release, at Qt Dev Days 2011 in Munich.

* browsing the QObject tree
* viewing and to some extend editing of QObject static and dynamic properties
* viewing and calling of slots of a QObject
* viewing of other introspectable QObject elements such as signals, enums and class infos
* listing of all inbound and outbound signal/slot connections of a QObject
* live preview of widgets, sometimes useful for finding layouting issues
* viewing of the content of any QAIM, very useful when debugging a proxy model chain for example
* browsing the QAPM hierarchy
* browsing of the QGV item tree of any QGV scene
* live preview of QGV items, inclduding showing their coordinate system, transformation origin, rotate/zoom/pan, QGV shoot-a-bug, etc.
* java script debugger, attachable to any QScriptEngine
* HTML/CSS/DOM/JS introspection/editing/profiling on any QWebPage
* browsing the QResource tree and its content
* browsing QStateMachines, their states and transitions
* showing all registered meta types
* showing all installed fonts
* showing all available codecs
* browsing of all QTextDocuments, editing them and viewing their internal structures
* visualization of layouts


## Feature Plan

Planned features that are not allocated to a release yet.

### Injectors

* Mac bundle injector
* Static "injector"
* Pintool based injector
* Injectors using different Qt plug-in systems (a11y, QPA)
* Injector auto-detector in the launcher to find the best available one

### Core

* Support for multiple probes for different BIC configurations (debug vs. release, different compilers or Qt versions), and dynamic selection of the appropriate one.
* Add generic infrastructure for reporting detected problems in a central place, such as:
    * shortcut conflicts
    * modeltest issues
    * nested layout margins
    * dangling QStates

### Tools

#### Model/View

* runtime attachable model test

#### Style Inspector

* support style hints, layout spacing, sub-element rects
* add QPaintBuffer paint introspection as done for QWidgets
* allow to modify QStyleOption parameters
* provide dummy widgets for styles that crash if the widget pointer is 0

#### Widgets

* model shows object rather than layout hierarchy

#### Object Visualization

* show signal/slot connections, and possibly also how often they are used



* ...
* add your ideas here
