-	kanal bezogene messages:


1 Bit  (/|2)
-	4 Bit (Nibble|16)
-	8 Bit (Byte|256)

-	MIDI documentation: http://support.ircam.fr/docs/om/om6-manual/co/MIDI-Concepts.html
- MIDI lexikon: http://home.snafu.de/sicpaul/midi/midi0d.htm

-	Control change, 3 Bytes : MIDI-Befehl, MIDI-Kanal, Controller-Nummer, Controller-Wert, Anfang/ Ende des Befehls 

- [Midi explanation](https://www.nyu.edu/classes/bello/FMT_files/9_MIDI_code.pdf)

-	Status-Byte (3 Bit = 1-8, MIDI-Befehl, 1-16, MIDI-Kanal) , Data-Byte (7 Bit = 0-127, Controler Nummer), Data-byte (7 Bit, Controller-Wert)

o	Erstes Bit: 1= Status-Byte, 0 = Data-byte
