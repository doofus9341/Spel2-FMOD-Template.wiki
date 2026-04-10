# Overview
Spelunky 2 uses FMOD Studio version **2.02.03** as its sound effects engine. In order to create new sounds for Spelunky 2 that can be used with the FMOD Studio api, the globally unique identifiers (GUID) for the mix buses and master bus must match those of the games master bank.

FMOD Studio does not provide a user interface to easily edit GUIDs. In order to make it easy to create new sounds for Spelunky 2, Spel2-FMOD-Template is configured with the correct GUIDs.

Using FMOD Studio instead of the lower level API allows you to use real-time audio effects, control signal chains, and automatically applies vanilla audio effects to music and sound such as automatic fading, smooth music transitions (e.g. when entering a shop), and audio filters (e.g. entering the backlayer, inside pipes, or when paused). Additionally larger mods may potentially benefit from shorter loading times, since FMOD banks load faster than individual audio files.

## Getting started

1. [[Setting up FMOD Studio|Setting-up-FMOD-Studio]]

2. [[Creating an event|Creating-new-events]]

3. [[Loading and playing events|Loading-and-playing-events-in‐game]]