---
layout: page-with-toc
title: Learnings
permalink: /learnings
---
This page contains a non-exhaustive list of projects I have embarked on over the years and the most important things I learned from them. Few are finished, but my focus has always been on advancing my knowledge of the tools and techniques required to build the things I get excited about. One of the things I enjoy most about working on personal projects with no deadlines is the freedom to really dig in to a concept and follow rabbit holes wherever they lead me, rather than having to settle for the minimum effective understanding needed to make a feature work. I feel this has made my long-term growth much more robust and thorough, but it's also just more fun!

The projects in most categories are listed in rough descending chronological order.

---
## Godot

### Musical Automata Engine
The main event as far as this portfolio is concerned! Go to [its dedicated page](/portfolio/musical-automata/overview) to see more.
- Additive synthesis fundamentals
- Nyquist-Shannon sampling theorem and related concepts
- Godot's `AudioStreamGenerator` and `Curve2D` nodes and `AudioEffect*` resources
- `AudioServer` interaction
- VFX via `WorldEnvironment` and `Environment`
- Lambda functions
- GDScript formatting strings
- Some finer details of many `Control` nodes
 
### Illuminator
I've been reading a lot about MUDs ([Multi-User Dungeons/Dimensions](https://en.wikipedia.org/wiki/Multi-user_dungeon){:target="_blank"}), and thought I would try my hand at a very basic implementation of one. An important feature I want to attempt to include is allowing players to add their own rooms and build out the world themselves. On hold fairly early in the process.
- Dialogue trees
- Dialogic (Godot plugin)

### Player's Notebook
![An image of a fantasy map with some hand-drawn notes on it. A bar of tabs along the top hints at the ability to change what is displayed in the pictured application.](assets/images/learnings/players_notebook_demo.png)

I play a lot of D&D, and I much prefer electronic character sheets to paper ones (they can calculate and track things for you as well as provide faster access to reference material), but I really miss the ability to just quickly scribble notes or draw on them. I have a Galaxy Tab S8+ with an S Pen, so I started making an electronic sheet that I can just grab a pen and draw on. I also began working on the ability to display images and pages besides just the character sheet for organizational purposes.
#### Built-in reference functionality
- Large-scale JSON parsing
	- Recursive search
- JSON schemas and definitions
- Various other elements of complex data structures
- Large-scale string cleaning and formatting
- GDScript formatting strings

#### Interface
- Combination pan + zoom multi-touch gestures (some fun math in this one)
- Using multiple 2D worlds and `SubViewport`s to draw tabbed pages of canvases/notes
- Efficient pen drawing in Godot (heavily studied  Marcus Brummer's [Lorien](https://github.com/mbrlabs/Lorien){:target="_blank"} to understand this)
- Fine manipulation of Godot `Control`s to create draggable and resizable data modules for customization of character sheets
- Detailed modular GUI component scene design

#### Other
- When to extend (inherit from) `Object` vs `RefCounted` vs other primitive Godot classes
- Godot `@tool` scripts, `EditorScript` class
- Detailed file I/O in GDScript
- Custom `ResourceFormatSaver`/`Loader`s
- Scene inheritance

### Chess
![A screenshot of a Godot debug window in which a chess application is running. It is early in the game. A black knight on f6 is selected, and its legal moves are highlighted, including the capture of a white pawn on e4.](assets/images/learnings/chess-demo.png)

Sometime in 2023 I decided to write a chess application in Godot, including both an interface and an engine to play against (how hard could it be?). Not going in totally alone, I used [Sebastian Lague's chess Programming Adventure](https://www.youtube.com/watch?v=U4ogK0MIzqk){:target="_blank"} as a sort of tutorial, though this was still tricky because he works in Unity/C#. Sebastian is amazing, I highly recommend his channel.
- Bitwise operations, bitmasks, binary flags, bitboards
- Forsyth-Edwards Notation
- Precomputing expensive operations when feasible based on output size and reusability
- Just so many 2D array/grid positional calculations
- Basic C# comprehension

### Drawing/shaders exploration
A few of my projects are simply playgrounds with no specific goal that I return to many times to explore various related topics. This one deals with various ways of drawing primitives to the screen in Godot, as well as understanding shaders better.
- Godot's `_draw()` callback
- Dual implementations of a Voronoi diagram (brute force with _draw() on the CPU vs shaders on the GPU) to compare performance
- Godot shading language (`*.gdshader`)
- `canvas_item` shaders
- Compute shaders
- Worley-pattern shaders
- Interacting with shaders from within GDScript

### Minesweeper
![A small screenshot of a custom minesweeper implementation running in Godot's debug editor. Some code is visible in the background outside the game window.](assets/images/learnings/minesweeper-demo.png)

Just a straightforward, bare-bones implementation of Minesweeper in Godot. Not a solver, just an interface for playing the game. On a revisit, it would be good to prevent the generation of boards that are impossible to solve, though I'm pretty sure that's an extremely rare occurrence.
- Lots of practice with simple 2D grid/array calculations
- Good practice separating view/controller elements from model elements
- Sprite sheet design in Aseprite

### Conway's Game of Life
An oldie but a goodie. I'd written an implementation in Scratch many years ago, and I wanted to do it better. This one definitely *is* better, but I'm sure there's still a lot of optimization that could be done on the update algorithm.
- Lots of practice with simple 2D grid/array calculations (just now realizing how many times that's come up!)
- This was notable as one of the first times I built dedicated debugging functionality into the program, rather than relying solely on engine tools and `print()`. There's an overlay that can be toggled to show internal state such as active cells and how many neighbors each cell has.
- Only check cells that might need to be updated (instead of the whole board) every frame - this was the primary improvement over the Scratch version

### SpaceTraders
This was a client for a game I stumbled on a few years back called [SpaceTraders](https://spacetraders.io/){:target="_blank"}, which is played entirely through HTTP requests to API endpoints! In it, players manage the details of a fleet of merchant ships in a fictional galaxy, including ship outfitting, contracts, cargo, crew, routes, fuel, and many other things. The idea is that it's a game for programmers, and a huge part of the fun is designing your own API wrapper and client to support the specific kinds of automation you want to do.
- HTTP requests in Godot
- Wrappers for API endpoints
- Parsing JSON (one of the first times, if I recall correctly)
- Extending built-in Godot classes specifically to enhance functionality rather than using them as a base for whole new types of objects
- Primitive CLI
- Multi-pane and multi-tab GUI dashboard for monitoring various game statistics

### Polar Clock
Under construction

### What's For Dinner?
Under construction

### Rocinante
Under construction

### Hero Battles
Under construction

### Planets simulation
Under construction

---
## Python

### Bouncer
![A screenshot of an automated message in a Discord server. The message informs new members of the steps they need to take to be verified and gain full access to the server.](assets/images/learnings/bouncer-demo.png)

When starting my Master of Science in Data Science in fall 2020, I was frustrated with the lack of human interaction in the 100% online program, so I started a Discord server for students to form community. That server is still going strong, with over 1100 members now! The bot I wrote, affectionately called "Bouncer", is an integral part of keeping it orderly (it helps enforce nickname standards and channel access).
- [discord.py](https://github.com/Rapptz/discord.py){:target="_blank"}, a Discord API wrapper written in Python
- Python decorators
- Asynchronous programming
- Object-oriented programming principles such as encapsulation/decoupling and separation of concerns implemented via Python module architecture
- Not angering the server my program is making requests to

### Advent of Code
Under construction

### Bungie.net API interaction
Under construction

---
## Linux
Under construction

---
## Misc

### Contributing
I've finally reached a point where I feel like I have enough knowledge, confidence, and comprehension of [Git](#git) to be able to lightly contribute to some open source projects! With Godot 7.2, I had my name in the [contributor cloud](https://godotengine.org/releases/4.7/){:target="_blank"} for the [first time](https://github.com/godotengine/godot/pull/116793){:target="_blank"}. Elsewhere, I've added small bits of code, other documentation edits, and opened [detailed issues](https://github.com/godotengine/godot/issues/121442){:target="_blank"}.

### Git
Somewhere around 2023 or 2024, while I was working on the [chess](#chess) project, I began seriously enforcing the use of version control in my projects. It's been a bumpy road, but I finally found [a GUI that helps me get my head around it](https://github.com/FredrikNoren/ungit){:target="_blank"}, and it's (unsurprisingly) changed the way that I work. I'm still learning best practices and occasionally still break something, but it's overall a huge improvement and I'm glad I finally got it to stick.

### Networking
Under construction

### This Portfolio
- HTML
- CSS
- Jekyll
- Ruby environment fundamentals

### Virtual Private Server
I decided earlier in 2026 that I wanted to move my Discord bot to a more generalized VPS so I could do other things on it as well, such as cloud hosting with Nextcloud. I learned a lot and it was going really well, but unfortunately, late 2026 proved to be *not a great time* to be a newbie web admin. I think I'll be migrating to a local Raspberry Pi and scaling back to just the bot for now to simplify things.
- systemd units and services (those man pages are DENSE)
- SSH and SFTP
- Debian (as opposed to Ubuntu or Mint)
- Booting into recovery mode :/
- Further familiarity with the Linux Filesystem Hierarchy Standard
- DNS record configuration
- [YunoHost](https://yunohost.org/){:target="_blank"}
- SSL certificates

---
## Music
Under construction
