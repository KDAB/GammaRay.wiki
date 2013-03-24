Overview on the ongoing work to enable remote debugging with GammaRay.

## Core
* split the ToolFactory for core/ui so we can also split plugins
* use ToolModel for the plugin info dialog, so we see the server state rather than the client one
* remote selection model sometimes "oscillates"
* add deferred QHeaderView configuration also for sort order (lost on column count reset), and possibly other QHeaderView settings as well
* compress dataChanged() signals in RemoteModel

## Server
* automatically pick a different port if the default one is already in use

## Client
* properly handle connection errors

## Launcher
* add support for SSH remote launch

## Tools
* split core and ui parts
* turn tools with QtWidget dependency into plugins (same for QtGui even?)

### Action Inspector

### Connections
* core/ui split done
* was using a proxy detacher optimization before, still needed considering the remote model (un)monitoring feature?

### Fonts
* font preview needs to be rendered on the server side

### Graphics Scene
* needs to be turned into a plugin

### KJobs

### Locales

### Messages
* core/ui split done
* qFatal handler still depends on QtWidgets

### Meta Objects
* core/ui split done
* initial tree expansion still assumes immediately populated model

### Meta Types
* core/ui split done

### Models

### Objects
* core/ui split done

### Object Visualization

### Resources

### Script Engines

### Selection Models

### State Machines

### Style
* needs to be turned into a plugin

### Text Codecs
* core/ui split done
* selected codecs model resets on text change, causing annoying flickering when used remotely

### Text Documents

### Timers

### Web Inspector

### Widgets
* needs to be turned into a plugin
