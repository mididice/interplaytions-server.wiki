import os
from os import listdir
from os.path import isfile, join
import pretty_midi
from django.conf import settings

test_p = settings.MEDIA_ROOT 
media_path = '/home/samdasu/midi/midi'
mypath = '1451390768'
path = os.path.join(media_path, mypath)
midifiles = [file_name for file_name in listdir(path) if isfile(join(path, file_name))]
notes = []
adding = 0
cello_c_chord = pretty_midi.PrettyMIDI()
cello_program = pretty_midi.instrument_name_to_program('Cello')
cello = pretty_midi.Instrument(program=cello_program)
for name in sorted(midifiles):
	print(name)
	if name.endswith('.mid'):
		midi_data = pretty_midi.PrettyMIDI(os.path.join(path, name))
		for instrument in midi_data.instruments:
			if not instrument.is_drum:
				for note in instrument.notes:
					note = pretty_midi.Note(velocity=note.velocity, pitch=note.pitch, start=note.start+adding, end=note.end+adding)
					notes.append(note)
		adding = midi_data.get_end_time()
			

cello.notes.extend(notes)
cello_c_chord.instruments.append(cello)
cello_c_chord.write('cello3.mid')
