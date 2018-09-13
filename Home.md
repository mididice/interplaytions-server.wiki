Welcome to the mididice-python wiki!
import pretty_midi
cello_c_chord = pretty_midi.PrettyMIDI()
# Create an Instrument instance for a cello instrument
cello_program = pretty_midi.instrument_name_to_program('Cello')
cello = pretty_midi.Instrument(program=cello_program)

# Add the cello instrument to the PrettyMIDI object

# Load MIDI file into PrettyMIDI object
midi_data = pretty_midi.PrettyMIDI('180827_01_midi.mid')
midi_data2 = pretty_midi.PrettyMIDI('180827_02_midi.mid')
# Print an empirical estimate of its global tempo
print (midi_data.estimate_tempo())
# Compute the relative amount of each semitone across the entire song, a proxy for key
total_velocity = sum(sum(midi_data.get_chroma()))
print ([sum(semitone)/total_velocity for semitone in midi_data.get_chroma()])
print(midi_data.get_end_time())
print(midi_data.get_onsets())
adding = midi_data.get_end_time()
# Shift all notes up by 5 semitones
for instrument in midi_data.instruments:
    # Don't want to shift drum notes
	if not instrument.is_drum:
		for note in instrument.notes:
			print(note.pitch, note.velocity, note.start, note.end)
			note = pretty_midi.Note(velocity=note.velocity, pitch=note.pitch, start=note.start, end=note.end)
			# Add it to our cello instrument
			cello.notes.append(note)

for instrument in midi_data2.instruments:
    # Don't want to shift drum notes
	if not instrument.is_drum:
		for note in instrument.notes:
			print(note.pitch, note.velocity, note.start, note.end)
			note = pretty_midi.Note(velocity=note.velocity, pitch=note.pitch, start=note.start+adding, end=note.end+adding)
			# Add it to our cello instrument
			cello.notes.append(note)

# Synthesize the resulting MIDI data using sine waves
cello_c_chord.instruments.append(cello)
# Write out the MIDI data
cello_c_chord.write('cello2.mid')