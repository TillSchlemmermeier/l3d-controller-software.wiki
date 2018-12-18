# MidiDiviceInitFile
-Map Midi Adresses
-specify Return Channels 
-initial values
-Button States ( midi Fighter) ? 

#  MidiDeviceClass

## init
* -- Load Device Config
* -- Initialize Device LEDS and Initialze thei return adresses(Dictionary ?)
* -- Initialize Midi-Values
* -- Initialize Dictionary With specific Keys for the Midi-Values

## readMidiValues
-- returns current MidiValues -> CubeWorld Interface

## sendMidiValues
-- set LEDs on Device

## logSignals
--log input and output signals to console
  


#MIDI Output

`# Prompts user for MIDI input port, unless a valid port number or name`
`# is given as the first argument on the command line.`
`# API backend defaults to ALSA on Linux.`
`port = sys.argv[1] if len(sys.argv) > 1 else None`

`try:`
    `midiout, port_name = open_midioutput(port, "output")`
`except (EOFError, KeyboardInterrupt):`
    `sys.exit()`

`note_on = [NOTE_ON, 60, 112]  # channel 1, middle C, velocity 112`
`note_off = [NOTE_OFF, 60, 0]`

`print("Sending NoteOn event.")`
`midiout.send_message(note_on)`
`time.sleep(1)`
`print("Sending NoteOff event.")`
`midiout.send_message(note_off)`