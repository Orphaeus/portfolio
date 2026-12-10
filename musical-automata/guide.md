---
layout: page-with-toc
title: Musical Automata Engine Guide (UNDER CONSTRUCTION)
---
## Feature List

### Graph type: Layer
- A type of graph composed of sequential layers that feed into one another, influencing the state of subsequent layers

### Layer options
- Configure layer behavior based on assigned register (soprano, alto, tenor, bass)
- Define an ambitus (range of included pitches)
- Select an oscillator (instrument/voice)
	- Sine
	- Triangle
	- Square
	- Saw
- Select pitch to activate when the automaton is first loaded
- Adjust visual horizontal spacing between cells

### Graph options
- Choose a tonic (ignored if `series_type=="none"`)
- Choose a series type (e.g. Ionian, pentatonic, octatonic, etc.)
- Control pitch selection by setting the point cost to activate a pitch outside the series and a total point budget for the whole graph
	- Cost can be scaled per-register
- Influence pitch selection with settings to adjust weight based on certain conditions:
	- Bonus for pitches included in the graph's series
	- Bias toward pitches closer to the active pitch
	- Bonus for pitches within two half-steps of the active pitch
	- Scalar to nearby bonus if active pitch is outside the series (encourages resolution of dissonance)
- Influence duration selection with per-register biases (e.g., bias the soprano toward sixteenth notes and the bass toward whole notes, vice versa, or anywhere in-between)
- Adjust visual vertical spacing between layers

### Other
- Activate/deactivate any cell at any time by clicking it
- Hear the volume vary as the automaton generates
	- Each layer varies individually but is loosely coupled to a master volume to prevent wide disparities between voices
- Save an automaton configuration to memory
- Load an automaton configuration from memory
- Reset the currently loaded automaton to its starting configuration
- Freely pause and resume generation
- View a detailed debug display including:
	- Which cells are inside the graph's current series
	- Each cell's weight from the last cycle
	- If points were spent to activate a cell outside the series, which cell it was and how much it cost
	- How many points total were spent in the last cycle, compared to the budget setting
	- Master graph volume
	- Per-layer volume
	- Rudimentary stdout

## Planned Features
- Tempo generation settings
- Consider recent voice movement vector when selecting next pitches (e.g. if we just jumped up by skip, maybe move down by step next)
- Layout options - choose to arrange cells in straight rows or staggered like keyboard keys
- Detailed layer editor (select each pitch instead of just defining a range)
- More oscillators and more sophisticated instruments
	- Hopefully can implement basic ADSR options via Godot's `AudioEffect` classes - may not be possible in web build because engine setting `audio/general/default_playback_type.web==stream` is experimental, and the other available configuration (`sample`) does not support `AudioEffect`s
- Rework rhythm/duration implementation to support triple subdivision instead of only duple
- Percussion??
- Complete the myriad of partially-implemented features :)
	- `Settings.prefer_flats` to toggle sharps/flats in pitch class names
	- Cell graphs (e.g. the original Life Tonnetz version of this project)
	- Volume generation settings
	- Consider current chord when selecting next pitches
	- Consider nearby chords when selecting next pitches
	- ...
