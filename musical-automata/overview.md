---
layout: default
title: "Musical Automata Engine: Overview"
---
![A screenshot of the desktop build of the automata engine running. There are four layers, each connected to the previous with a glowing trail. One node is active in each layer, brightly glowing. The bottom layer's node is purple, the second and third are blue, and the top is green. The background is black but filled with a soft glow from the active nodes.](cover-image.png)

&nbsp;

Around the end of 2025, I encountered [this excellent interactive explainer](https://teropa.info/loop/#/title){:target="_blank"} about generative music, and was immediately fascinated. I also read [this talk](https://www.inmotionmagazine.com/eno1.html){:target="_blank"} by Brian Eno from the 1996 Imagination Conference in which he discusses his journey into generative music (I highly recommend it!), and it inspired me to take a crack at it myself. The result is this thing I'm calling a Musical Automata Engine.

Above, you can see the basic structure of the automata that can be created with it. While I initially experimented with a combination of Conway's Game of Life and a Neo-Riemannian Tonnetz, I found that to be too chaotic and shifted to a layer-based architecture. Each layer chooses a cell (pitch) to activate, accounting for the restrictions imposed by the current ruleset, then feeds its updated state forward to the next layer, which repeats the process. Once all layers have chosen a pitch, it begins all over again. This arrangement lends itself much better to musical results than a Tonnetz with some fairly vanilla Life rules slapped on it.

Follow the links below to see a tour of the engine's features, download a build to run locally, or try it immediately in your browser. Please note that due to limitations of Godot's web exporter, the browser build uses a less capable renderer and is thus significantly less pretty.

{% include card_list.html collection=site.data.mae-overview.cards %}
