# Application Concept: SimDrivers.ControlStalkBridge

Version: 1.0

Make more sim drivers experience more realistic with hardware and gaming control situation like turning indicator alignment with hardware position, cruise control and wiper control as they position stay.

## Problem & Pain

Start from bad gaming experience with MOZA Pit-House and Multi-function stalks on Euro Truck Simulator 2 (ETS2) has many akward input mapping not-sync with game telemetry.

- Turning indicator not matcch with hardware position, many time push to turn with ligh weight (as temporary turning signal for lane change in real life) make the indicator trigger on foever and can't to turn it off.
- When turn headlight switch too fast (like turn 2 position at once to open low beam). It's will detect only 1 turn and not activate lightmode in game correctly.
- When change wiper position too fast (like push into 3 position at once) same as light switch. it not correctly open to right position
- Cruise control resume switch they can use use as resume. actually should be resume/cancel in same position.

## Goal and Target

To solve issue above and can add more additional function in future this need to have base features below.

- Support multiple games experience as a modular install each game module. Can manage install/uninstall module in-app
  - focus on ETS2 only for now
  - another example games list in future: ETS2, ATS, Beam.NG, AssettoCorsa series
- Mainly aim to sync game telemetry and control game matching with hardware (input) position
- cross-platform support (windows/linux)
  - focus on windows only for now
- open-end to support another HW not strict for MOZA (example for chinese HW stalks for sim gaming)
  - focus on MOZA for now
- Direct input/control this application and game
- Can detected installed game support (steam/local installed) and has automate action to install pluging for game if needed.
- Planning license follow this
  - base application for free
  - each game module need to activate license with specified expiration date

## Document Revision

1. Initial requirement and concept.
