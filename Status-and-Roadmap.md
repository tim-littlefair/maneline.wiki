# Status

## Development environment

As at baseline releases v0.3.3 and v0.3.6 (described below), the application is under development using a primary development environment of Ubuntu 26.04.1 LTS 'Resolute Racoon'.  I would expect that it would be relatively easy to reproduce a viable build environment on a Debian or Debian-based OS providing the major SDK dependencies (Java JDK 25, Lua 5.4, Python 3.14) are supported.

The development environment can be constructed by running the script scripts/rebuild_sdk.sh, supplying a tag which will be used as the directory name for a development SDK for the project, which will sit in the filesystem as a sibling alongside the cloned sandbox of the maneline git repository.  Typical usage for the primary developer is:

```
./scripts/rebuild_sdk.sh ml-sdk-YYMMDDx
source ../ml-sdk-YYMMDD.x/sdk-vars.sh
```

In the script above, YYMMDDx is a placeholder for the current date with a single-letter suffix.

The intention of this framework is to allow multiple SDKs to coexist so that an older SDK remains available until the developer is confident that a newer one matches it in terms of stability/functionality.

The primary test environment is a suite of Raspberry Pi hardware including instances of the following models:
- RPi model 5
- RPi model 4
- RPi model 3A
- RPi model Zero-W-2

Software is deployed to the test devices using the balena.io framework.

The software can also be tested on the Linux development environment by running the script scripts/run_web_cli.sh.

The SDK and runtime scripts have also been successfully run at various times on out-of-support Macbook Pro computers running macOS versions between 10.12 and 15.7.  This platform is not tested often and it is not a priority to repair it if it breaks.

## Runtime capabilities

When run on a supported RPi device with a USB connection to a supported Fender modelling amplifier
and a directly connected HDMI or LCD display, the display will show a screen with the following items displayed:
- the project icon/logo
- the version number of the Maneline application
- the Fender amplifier model name and firmware version
- the slot number and name of the preset selected on the amplifier
- the names of the stomp/modulation/amp/delay/reverb software models which make up the preset's signal chain
- the HTTP (not HTTPS) URL for the web server running on the RPi which is serving a UI enabling presets to be set remotely
- a 2D barcode for the URL above.

Assuming that the RPi is on a local wifi or ethernet network, other devices on the network can access the UI using a web browser.
The UI is presently optimized for display on a non-Retina iPad, but can be presented on a workstation/laptop or any other reasonably
sized landscape tablet:

![Maneline web UI on iPad](https://github.com/tim-littlefair/maneline/blob/main/docs/images/monitor-attached-to-pi-displaying-webui.png)

The web UI allows the user to switch presets using the browser.  It also allows the user to download logs and preset data exported from the amplifier for inspection.

# Baseline releases

## v0.3.X
TBD

## v0.4.X
- Add support for sending JSON preset definition to supported amp types as a new preset

## v0.5.X
- Add support for BLE control over Mustang Micro Plus

## Post 0.5.X
Review project progress, decide whether to add further features or move on to other projects.

## Cosmetic fixes
Too many to list at the moment

## Other enhancements
These will be worked on opportunistically.  Any given item may or may not be integrated into any given release listed above.

Add support for recording over USB (and BLE?)

Add support for repertoire
- .abc format music display
- accompaniment?
- list of recordings

## Permanently out of scope for this project

### GUI for editing presets

JSON presets can be edited using a text editor, JSON validation may or may not be implemented)

A GUI for editing presets on Linux is provided by the existing 
[mustang-plug](https://packages.debian.org/sid/mustang-plug) 
application.


