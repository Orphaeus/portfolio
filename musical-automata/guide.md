---
layout: page-with-toc
title: Musical Automata Engine Guide
---

## Welcome
Welcome to the guide for my musical automata engine! For a quick overview, read [Basic Instructions and Controls](#basic-instructions-and-controls), then skip to [Feature Summary](#feature-summary). For a complete walkthrough, keep reading!

---
## Basic Instructions and Controls
(See [How It Works](#how-it-works) for explanations of what all these terms mean!)
### Bottom Control Panel
Along the bottom of the screen are several buttons. From left to right:
- **"Reset"** - Reloads the currently selected automaton, erasing all modifications and activating the starting pitches.
- **"Clear"** - Deactivates all cells and pauses generation.
- **"Start/Stop"** - Starts or stops generation.
- **"Save Automaton..."** - Opens a file explorer to allow the user to save the current automaton configuration to memory.
- **"Load Automaton..."** - Opens a file explorer to allow the user to load an automaton from memory (either an included example file or one that the user has saved previously)

Above the row of buttons, across the width of the screen, is the **status indicator**, which will read either "STOPPED" or "RUNNING" according to the state of the automaton.

Above the status indicator, to the far right of the screen, is the **"Toggle debug"** button. This activates a debug overlay which displays many different [kinds of information](#detailed-debug-display) about the automaton's state.

### Edit Menus
By right-clicking anywhere in the automaton, you can open a context menu that can contain two options: **"Edit graph..."** and **"Edit layer..."**. You must click within the bounds of the graph to see the former, and you must click within the bounds of a layer to see the latter.
#### Edit Graph
This opens the graph editing menu which exposes many of the settings that control generation for the automaton, specifically at the graph level. They are divided into three sections: "General", "Pitch Selection", and "Duration Selection".

##### General
- `Graph.General.Tonic` - The pitch class to base [series](#series) calculations on (ignored if `Graph.General.Series_type == "Chromatic"`)
- `Graph.General.Series_type` - The kind of [series](#series) (very similar to a scale) the graph should use
- `Graph.General.Spacing` - The visual spacing between layers
- `Graph.General.Layers` - Settings for each layer in the graph

##### Pitch Selection
- `Graph.Pitch_Selection.Cost.Budget` - How many activation points may be spent over the course of a cycle
- `Graph.Pitch_Selection.Cost.Base_non-series_cost` - How many activation points it costs to activate a cell whose pitch is not included in the graph's series
- `Graph.Pitch_Selection.CostRegister_cost_scalars` - Cost multiplier applied to layers based on their [`Register`](#register) setting
- `Graph.Pitch_Selection.Weight.Series_bonus` - The bonus weight given to cells whose pitches are included in the graph's series
- `Graph.Pitch_Selection.Weight.Stepwise_motion_bias` - The bonus [weight](#weight) given to cells that are closer to the currently active cell (encourages stepwise motion instead of skipwise motion)
- `Graph.Pitch_Selection.Weight.Resolution_bonus` - Extra bonus weight given to cells within two half steps of the currently active cell (encourages voice-leading within a series, e.g., ti -> do, fa -> mi)
- `Graph.Pitch_Selection.Weight.Non-series_resolution_scalar` - Multiplier applied to the resolution bonus if the currently active pitch is not in the graph's series (encourages resolution to in-series pitches) (Note: as implemented, this may not behave as intended)

##### Duration Selection
- `Graph.Duration_Selection.Register_duration_biases` - Whether each layer is biased more toward shorter or longer [durations](#duration-selection)
- `Graph.Duration_Selection.Duration_bias_strength` - How strongly the duration bias affects duration selection

#### Edit Layer
This opens the layer editing menu which exposes the rest of the settings that control generation for the automaton, specifically at the layer level.
- `Layer.Register` - What [register](#register) this layer is labeled as
- `Layer.Ambitus` - The range of pitches included in this layer. Defined by a starting and ending pitch.
- `Layer.Starting_pitch` - Which pitch will be active when the automaton is first loaded
- `Layer.Oscillator` - Which oscillator/voice/instrument this layer uses to play its pitches
- `Layer.Spacing` - The visual spacing between cells

---
## Background
This project was inspired by three main things:
- [This excellent interactive explainer](https://teropa.info/loop/#/title){:target="_blank"} about generative music
- [This talk](https://www.inmotionmagazine.com/eno1.html){:target="_blank"} by Brian Eno from the 1996 Imagination Conference in which he discusses his journey into generative music
- Conway's Game of Life, and cellular automata more broadly

The initial conception of this program was to take Life and apply its rules to a Neo-Riemannian Tonnetz. Within a few hours, I was able to get a protoype together, and it worked pretty well:

![An 8-by-8 rhomboid section of a Neo-Riemannian Tonnetz. Nine cells are active, with the ones closer to the bottom left being darker reddish-purple, and the ones closer to the top right being brighter purplish-blue.](/portfolio/assets/images/tonnetz-x-life.png)

Unfortunately, [it kind of just sounded like a cat rolling on a piano.](https://www.youtube.com/watch?v=TFkHasl7xOo){:target="_blank"}[^1] I still think it was really cool, though - it totally feels like the Game of Life, and you can even see some oscillators and still lifes pop up over the course of the run. I'm intending to revisit this architecture at a later time, and have laid the groundwork to support it within the current version of the engine.

<!-- <iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/TFkHasl7xOo" title="Tonnetz x Life demo" frameborder="0" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe> -->

---
## How It Works
The current version of the engine was inspired by the structure of a neural network (sequential layers that feed into and affect each other). My feeling regarding the Life Tonnetz was that
- It was too chaotic
- Too many pitches/cells were active at a time

I had hoped that the Tonnetz's encoding of voice-leading relationships might lead to some emergent natural-sounding movement and tone combinations, but that doesn't seem to be the case (at least with the default Life rules).

Instead, I started brainstorming ways to formalize the vertical (harmonic) relationships and structures we're used to in modern western music. That led me to the sequential method present in the current version - arrange the automaton into voices; select the bass pitch first; then, taking into account all previously selected pitches, select the pitches for each successive higher voice. Once I got there, it wasn't much of a leap to start thinking of the voices as layers in a network, each representing a collection of possible pitches.

That felt exciting to me since I recognized it as being very similar to how neural networks are constructed. I still think this is an interesting aspect of the engine, but in all honesty, there's really not many more similarities than the general structure and feed-forward nature. There's no prediction or output layer in this case; the output is simply the overall state of the network, since the whole point is just that each active cell/neuron plays a tone when active. Additionally, the cells are not true neurons since they don't have activation functions and in fact don't do any calculations themselves at all. The pitch selection is done completely separately (at the graph and layer levels) and the cells simply play sound when they're told to.

### Graphs, Layers, and Cells
So why are the different automaton components called what they are? There's a straightforward reason for each:
- "Cell" is inherited from the original Life version of the idea
- "Layer" is both a simple visual descriptor and a nod to neural networks
- "Graph" is, loosely speaking, borrowed from graph theory.

The more time I spent thinking about how all these pieces fit together and connect with each other, the more I kept running across ideas related to graph theory. As with neural networks, I don't think there are any particularly strong connections here, but I do think that the concept of a *graph*, a structure that models pairwise relationships between objects, is relevant. The graphs in my project are just very simple directed ones. Thus, the overall scheme for automata in this engine looks like this:
- **Cells** play sound and are the primary visual elements
- **Layers** are composed of sets of cells
- **Graphs** are composed of sets of layers

Each cycle (or "generation", to continue to call back to Life), the following process occurs:
1. The graph initiates pitch selection in the first/bottom layer
2. The bottom layer selects a pitch based on the configured rules and current state, then reports back to the graph
3. The graph initiates pitch selection in the next layer, passing on information about the updated state (the result of the selection in the first layer)
4. Repeat 2-3 until all layers have selected a pitch

Pretty simple. Where it gets interesting is with those configured rules I just mentioned.

### Pitch Selection
Organizing cells into layers and selecting pitches in order from lowest to highest doesn't just magically produce recognizable harmonic structures. That process lays the foundation, but we need rules that operate on top of it that tell the layers to pay attention to each other the way voices in a musical composition do. 
#### Series
In this engine, a **series** is a collection of pitches that are preferred by the selection algorithm. There are fifteen series types currently (plus "None"), including things like "Ionian", "Lydian", "Pentatonic", "Blues", and "Octatonic". These are obviously all types of scales, so why the name "series"? Well, when I was originally working on the rules to describe vertical relationships, I started with just one collection, the overtone series. I felt that this had the best chance of supporting emergent voice-leading and harmonic behavior, and it was in fact pretty good. I later decided to add all kinds of scales as well, but preserved the "series" name since the overtone series was retained as an option.[^2] A `Tonic` setting is included for defining the basis of the series of the selected type.
> Related settings:
>
> - `Graph.General.Tonic`
> - `Graph.General.Series_type`

#### Cost
The simplest thing that happens when selecting pitches to activate is to limit the number of cells not included in the graph's selected series that may be activated (i.e., how many "out-of-key" notes can be played at once). To enforce this, each cell is assigned an activation cost, and the graph is given a budget of activation points to spend over the course of each cycle. It cannot exceed this budget. This allows for strict control of vertical (inter-layer) entropy and has no effect on horizontal (intra-layer) entropy.
> Related settings:
>
> - `Graph.Pitch_Selection.Cost.Budget`
> - `Graph.Pitch_Selection.Cost.Base_non-series_cost`

#### Weight
Cost constrains inter-layer entropy, while another mechanism, weight, constrains intra-layer entropy. When a layer is arrived at in the generation cycle, each of its cells' costs is calculated first, and any that are cost more than the number of points remaining in the budget are removed from consideration. Next, the remaining cells are assigned weights, or probabilities of being chosen. Cells whose pitches are inside the graph's series get a higher base weight. Presence in the series is the primary factor that influences weight by default, but there are others that may be strengthened or weakened:
- A bias depending on how close a cell is to the currently active cell (to influence the tendency to use stepwise or skipwise motion)
- An extra bonus for cells within two half-steps of the currently active cell
- A scalar to increase the effect of the above bonus further if the currently active cell is not in the series (to encourage resolution of tension)

After all factors are considered, a weighted random selection is performed to pick the cell to activate next.
> Related settings:
>
> - `Graph.Weight.Series_bonus`
> - `Graph.Weight.Stepwise_motion_bonus`
> - `Graph.Weight.Resolution_bonus`
> - `Graph.Weight.Non-series_resolution_scalar`

##### *A Note On Randomness*
I really like the way the engine has turned out so far. However, there is a part of me that is significantly disappointed to have left behind the determinism of an algorithm like Life, which is part of why I hope to revive the Life Tonnetz as a type of graph in the engine. Conway's search for extremely simple rules that give rise to extremely sophisticated behavior is inspiring to me, and I do feel like something of my original vision for this project has been lost by abandoning such simplicity and predictability.

### Duration Selection
Duration selection is currently much simpler than pitch selection, but it is tied to the [Register](#register) setting; any layer without a register assigned cannot be affected by duration selection settings. The fundamental mechanism at work is weighted randomness, much like pitch selection, but unlike pitch selection, duration weighting is applied along a smooth gradient. Durations are ordered from shortest (sixteenth note) to longest (whole note), and for each layer, a single point on that range is selected as the bias position. The closer a duration is in the range to the bias position, the more likely it is to be chosen. For example, if the soprano's bias position is at "dotted quarter note", then "dotted quarter note" is most likely to be selected, followed by "quarter note" and "half note" (equally), then "eighth note" and "dotted half note" (also equally). This is visualized in the edit menu with a slider normalized from `0.0` to `1.0` - the closer to `0.0` it is, the shorter the duration it is biased towards, and the closer to `1.0` it is, the longer the duration it is biased towards.

The strength of the bias can also be increased (making the bias stronger and its effect fall off more sharply to either side) or decreased (making the bias weaker and its effect fall off more gradually to either side).

One way in which this setup could be tweaked and possibly improved would be to increase the granularity of the possible duration values. At the moment, there is no way to select a duration of "one half note and one eighth note", for example; the scale progresses in order through sixteenth, eighth, quarter, half, and whole note (and the dotted counterpart of each of the first four).
> Related settings:
>
> - `Graph.Duration_Selection.Register_duration_biases`
> - `Graph.Duration_Selection.Duration_bias_strength`

### Miscellaneous
#### Register
Each layer has a `Register` setting which influences how other settings affect the layer. By itself, `Register` does nothing; its only function is to modify other settings or selectively apply them. Those settings include:
- Activation cost (scales per register)
- Duration bias (adjusts bias position per register)

Together, these options can be used to create a variety of results, such as:
- Non-series pitches being very expensive to activate in the bass layer, but much cheaper in the alto or soprano layer
- Biasing the bass's duration selection towards whole notes and the soprano's toward sixteenth notes
- Vice versa and anything in-between!

> Related settings:
>
> - `Layer.Register`
> - `Graph.Pitch_Selection.Cost.Register_cost_scalars`
> - `Graph.Duration_Selection.Register_duration_biases`

#### Volume
Volume animation is one of the newest and least-mature features in the engine. Currently, it is not able to be influenced by the user and simply varies according to some defaults configured within the program.

Each layer varies its volume individually, but they are loosely coupled to a master volume that influences the whole graph. This is intended to prevent large disparities in volume between layers.
> Related settings:
>
> - None that are user-accessible yet :(

---
## Feature Summary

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
- Choose a tonic (ignored if `Graph.General.Series_type == "Chromatic"`)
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

#### Detailed debug display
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

---
[^1]: Embedded video hopefully coming soon; Godot web builds require cross-origin isolation to be enabled, which prevents embedding external content.
[^2]: Do note though that at the time of this writing (2026-12-10), the overtone series data has not yet been converted to the new format I created to support the encoding of scales. It's on the (ever-growing) to-do list!
