Remaining core todo tasks.

- Implement channel scheduling logic to allow switching between form/color permutations (one channel for form, one channel for color) and other channels that have patterns that shouldn't be permutated with color because they have their own form and color as their pattern.
- Implement audio detection based switching to and from audio responsive patterns and standard visual patterns (still need to collect and average some samples over time, rest of structure already in place).
- Some method of choosing games/keyboard mode/passive patterns.  Maybe with Keyboard?  Need some way to break keyboard out of keyboard playing mode then.  Maybe a long secret note sequence that will hopefully never be played?  Other option is center pad on roll-up midi drum kit.  Need some kind of gate, like hit it 5 times.  Or maybe hit it once to enter game mode and then if no drum pad hits for awhile, revert back to standard mode.
- OSC control with TouchOSC or more likely finish with my custom Android app.  Export existing mode buttons in the UI as component parameters so that they get OSC addresses.  Not super critical since it would be better to mode select via the drum pads (allows anybody to mode switch).
- Implement auto-restart.  Create .bat file for running processing-java.exe with correct arguments.  Create AutoHotkey script for restarting on crash.  Windows Service Wrapper doesn't play nice with a Processing exported application.  stdout/console is being eaten so it is difficult to debug and there are some low level windows OS complications with services that need UI interactivity. It never crashes but if this is not implemented then it will crash.
- Implement wire-tracing panel test.  A snake of some length that lights leds in wire sequence.  Iterate through panels (see PanelTest)
- Modify existing panel test to have knobs for exact panel/led positioning.
- Handle lighting in keyboard area.  Probably just create an LXDatagramOutput that is not registered with LXEngine and pass it an array of colors.  Need to verify it doesn't create any conflicts in the lx engine (I think the only lx dependency is that it creates some initial buffers based on the number of points in lx.model.
- Add code from RainbowBias effect to RainbowDatagram.pde to allow for color/intensity correction due to background rainbow paint scheme.
- Configure a FLStudio sampler for sound effects for Flamingo Race game that are mapped to midi notes put out by various pads.
- Create an full Audio Shadertoy that passes the correct 512 FFT and 512 bytes of the audio waveform (yes, standard shadertoy api is broken since 512 fft values actually requires 1024 audio samples).  Luckily Nyquist is dead already and won't be at burning man.
- Import all appropriate hexeosis gifs.
- MORE PATTERNS!
