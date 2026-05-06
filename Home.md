# Overview
Spelunky 2 uses FMOD Studio version **2.02.03** as its sound effects engine. In order to create new sounds for Spelunky 2 that can be used with the FMOD Studio API, the globally unique identifiers (GUID) for the mix buses and master bus must match those of the games master bank.

FMOD Studio does not provide a user interface to easily edit GUIDs. In order to make it easy to create new sounds for Spelunky 2, Spel2-FMOD-Template is configured with the correct GUIDs.

Using FMOD Studio instead of the lower level API allows you to use real-time audio effects and control signal chains. If events are routed correctly, vanilla audio effects will be automatically applied to music. These effects include automatic fading, smooth music transitions (e.g. when entering a shop), and audio filters (e.g. entering the backlayer, inside pipes, or when paused). Mods with a large number of audio assets may potentially benefit from shorter loading times, since FMOD banks with a large number of audio assets will load faster than loading individual audio assets.

## Documentation

While this Wiki covers some information about FMOD, it is recommended to review the official documentation for both [FMOD Engine Studio API](https://www.fmod.com/docs/2.02/api/studio-guide.html) and [FMOD Studio](https://www.fmod.com/docs/2.02/studio/welcome-to-fmod-studio.html).

FMOD Studio's documentation is available locally, and can be found in the `documentation` folder where FMOD Studio was installed. Documentation can also be accessed by opening FMOD Studio and pressing F1, or selecting `Help > User Manual`.

**Note**: Only a limited selection of the FMOD Studio API is available in Overlunky. Check the Overlunky [API documentation](https://spelunky-fyi.github.io/overlunky/) for details.