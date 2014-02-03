This page is used to track the status of support for QtQuick2 throughout GammaRay.

## Core

* allow plug-ins to add custom property editor pages
* allow navigating to objects referred to in properties

## QML Support Plug-in

* properties for QQmlComponent, QQmlContext, QQmlEngine [DONE]
* display of QQmlError [DONE]
* support for QQmlListProperty
* display QML IDs in the object tree

## QtQuick2 Scene Inspector Plug-in

### Visual scene inspector

* scene selector [DONE]
* scene model following visual parents [DONE]
     * highlight visible items [DONE]
     * mark out-of-view items?
     * type icons as in the widget model [PARTIAL]
* scene preview, selected item shows bounding box, child area, baseline, margins, etc.

### Type support

* properties for QQuickWindow/View [DONE]
* properties for QQuickItem

### Integration

* in-target QQuickItem picking [DONE]

## Other Tools

### Model Browser

* target crashes when selecting a QQmlListModel

### Timer Profiler

* support for QQmlTimer and QUnifiedTimer

## Unsorted ideas

* focus debugging?
* QtQuick controls layouting - similar to what we have for widgets?
* visualize implicit sizes
  * warn about MouseAreas or Items with children that have size 0,0
* visualize states and transitions?
* visualize layers, anchors, etc?