# Status

As at baseline releases v0.3.3 and v0.3.6 (described below), the application is under development using a primary development environment of Ubuntu 26.04.1 LTS 'Resolute Racoon'.

The development environment can be constructed by running the script scripts/rebuild_sdk.sh, supplying a tag which will be used as the SDK directory name, which will sit in the filesystem as a sibling alongside the cloned sandbox of the maneline git repository.  Typical usage for the primary developer is:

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


