# Developing GammaRay

This page is for modifying/debugging GammaRay itself, it's irrelevant if you only want to use GammaRay to debug your own application.

## Debugging the probe

The probe is loaded into the target application, so attaching a debugger at runtime works as usual. Attaching the debugger at startup is tricky though, as you need to get in between the injector and the target.

### Unix

There's an environment variable GAMMARAY_GDB, when set to 1 it attaches gdb and stops the target from within the injector.

There's also variables for doing the same with Valgrind, see processinjector.cpp.

### Windows

TODO