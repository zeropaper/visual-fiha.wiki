# Supported MIDI devices

- Korg
  - [Kaos Pad 3](https://github.com/zeropaper/visual-fiha/blob/master/src/midi/devices/korg/kp3.js)
  - [nanoKontrol2](https://github.com/zeropaper/visual-fiha/blob/master/src/midi/devices/korg/nk2.js)
- Akai
  - [LPD8](https://github.com/zeropaper/visual-fiha/blob/master/src/midi/devices/akai/lpd8.js)
- Novation
  - [Launchpad Mini](https://github.com/zeropaper/visual-fiha/blob/master/src/midi/devices/novation/lpm.js)

# Adding a device

1. fork the repository
1. [[install for development|Development]] locally
1. plug your MIDI device
1. open the developer tools console of your browser and enter
   ```javascript
    navigator
      .requestMIDIAccess()
      .then(function(MIDIAccess) {
        MIDIAccess.inputs.forEach(function(input) {
          if (input.manufacturer) {
            console.info('manufacturer: "%s", name: "%s"', input.manufacturer, input.name);
          }
        });
      });
   ```
1. create a file in the relevant folder (under src/midi/devices, create one if needed) based on the [src/midi/devices/_template.js](https://github.com/zeropaper/visual-fiha/blob/master/src/midi/devices/_template.js)
1. in your new file edit the "prefix" of the mappings object based on the name of the MIDI device (use something short)
1. add the reference to your file in the [src/midi/state.js](https://github.com/zeropaper/visual-fiha/blob/master/src/midi/state.js) using the device manufacturer and name (as they appear in the console)
1. start the development server `npm run run:dev`
1. edit the file you created to map the events (sorry, difficult to be more specific, look at the console output when you play around with your controller and the existing files for direction)
1. commit, push and create a pull request