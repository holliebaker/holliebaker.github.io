# About.

<img alt="Photograph of Hollie, head and shoulders, against a red brick wall" src="./head.jpg" style="float: right; width: 250px; margin: 1rem" />

I'm an [associate lecturer](https://www.bathspa.ac.uk/our-people/hollie-baker/) in Computer Science and Creative Computing at [Bath Spa Un]i(https://www.bathspa.ac.uk/). 

I also work with [Bristol Braille Technology CIC]https://bristolbraille.org) developing software for their [Canute Scientific multi-line Braille workstation](https://canute-scientific.bristolbraille.org/). My current project aims to improve access to mathematics through Braille. 
As a Braille reader, I'm excited to work on Bristol Braille's open source projects which improve access to STEM subjects for blind people, and allow them to collaborate with sighted colleagues on an equal footing.

### The Harefoot Project.

I'm currently working on the [Harefoot project](https://harefoot.dev), a text mode office suite. We're thrilled to be funded by the [NLNet Foundation's NGI0 Commons Fund](https://nlnet.nl/commonsfund/).

Our aim is to bring the apps that Bristol Braille created for their [Canute Workstations](https://gitlab.com/Bristol-Braille/) to the mainstream. 
With a screen of 9x40 to work with, their user interface is clean and efficient, maximising data and minimising noise, which benefits blind and sighted users alike.

## Tactile graphics on the Index Braille Embosser

We are lucky enough to have an [Everest embosser](https://indexbraille.com/product/everest-d-v5/) Braille embosser at the university, and my latest *thing* has been using it to print tactile graphics. 

<img alt="Preview of aa snowman, green dots are displayed on a black background" src="./index-snowman.png" style="float: right; width: 250px; margin: 1rem" />

Index have a [Windows app](https://indexbraille.com/learn-more/index-braille-tactile-graphics/) for converting images into files that can be embossed on their machines. it works well, but I wanted a simple command line tool.
index Braille's protocol was beautifully simple: just give it a list of cartesian co-ordinates and it'll make dots in those places.
So I built [this](https://github.com/holliebaker/path2dots). it's a python script that traces the paths in an SVG file to create trails of dots on paper. It is far from perfect, but at least now it doesn't tear the paper!

### Canute Demonstrations.

I've also produced some demonstration and promotional videos for the Canute, as well as exhibiting with Bristol Braille at sight loss events, most recently [Sight Village Central](https://www.qac.ac.uk/exhibitions/sight-village-events-2026--dates--venues/1080.htm), and demonstrated how the Canute can be used in maths and computer science at [New College Worcester](https://ncw.co.uk). 

Watch our demo videos, with Steph Sergeant, director of [Vision Through Sound](https://www.visionthroughsound.co.uk/) on [Bristol Braille YouTube channel](https://www.youtube.com/@bristolbrailletechnology8169).
<iframe width="100%" height="100%" src="https://www.youtube.com/embed/videoseries?si=SpMLwoNDXhONGOb9&amp;list=PLT4qC2AcmGbehS5U-6YqyIosIpACxGHq_" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Side Quests

- [Harefoot](https://gitlab.com/harefoot/harefoot): text mode productivity suite based on Bristol Braille's apps.
- [path2dots](https://github.com/holliebaker/path2dots): a script for converting SVGs into `.ibe` files which can be embossed as dotty graphics on [Index Braille embossers](https://indexbraille.com/).
- [Console Graph Theory](https://gitlab.com/holliebaker/console-graph-theory): born from a [transport map application for the Canute](https://www.youtube.com/watch?v=eyMrDcISekU) and a desire for Braille graphs for a lecture on Monday, I spent a weekend adapting the [tactile transport maps](https://gitlab.com/Bristol-Braille/console-condensed-cartographs) to show [GraphViz](https://graphviz.org/) files. I had great fun adding (oddly satisfying) edge scrolling, neighbour and connected component filters, and the ability to annotate and edit the graph, saving it back to GraphViz format. 

- The Creative Industry Challenge students at BSU took the graph viewer and transformed it into an interactive fiction creator and viewer. Aftor all, in computer science, anything can be a graph if you look at it the right way. The [Story Tree](https://gitlab.com/Bristol-Braille/console-story-tree) lets you play stories, containing mini games, on the Canute, as well as work with the story's tree structure in the graph viewer, and export to twine. 

- [twine2canutelib](https://gitlab.com/Bristol-Braille/twine2canutelib): is a rudimentary Twee viewer that lets you play through a Twine story using the Canute menus. Right now it only supports links, no scripts, although I could be tempted to add to it if I find the time. 

- [Multi-line Orca](https://gitlab.com/Bristol-Braille/orca): a fork of the Orca Screenreader for Linux which implements multi-line Braille support for the Canute. A friend hacked a proof of concept in a day, and I ran with it. 

- The same friend modified [the Canute BRLTTY driver](https://gitlab.com/holliebaker/brltty) to have it update from the cursor outwards as opposed to from the top down. I think it's the best thing ever, and polished it off by adding a config option and a runtime parameter so that modes can be switched to suit the application.

- [Console Chess](https://gitlab.com/holliebaker/console-chess): a tactile chess game for the Canute --- just a fun project for learning Curses and trying out multi-line Braille development, but Bristol Braille liked it, and now it's on the Launcher Menu!

- [Escapepod](https://github.com/y20k/escapepod): I labelled some buttons in this app, which I still enjoy using today. 

Past projects that I've let go a bit stale:

- [BusStopNotification](https://github.com/holliebaker/BusStopNotification): a react native app which calls the [bustimes.org](bustimes.org) api and shows live tracking information for specific buses. The goal was to have it notify you when your bus was approaching so you could start waving madly at any large-sounding vehicles, but PhD corrections happened, and I never got around to it. 

- [DeepSpeechTrainer](https://github.com/holliebaker/deep-speech-trainer): a react native app (I was working at Mayden and emmersed in web technologies at the time) for submitting voice snippets to be used to customise a TTS model. 

- [tag-talk](https://github.com/holliebaker/tag-talk): a simple android app that let you write text strings to NFC tags and read them back using text to speech when they were scanned. It seemed like a good idea at the time, and commercial products that do similar things exist ([RNIB Pen Friend](https://shop.rnib.org.uk/products/rnib-penfriend-3-audio-labeller) and [Hable Speech Labels](https://www.iamhable.com/en-om/pages/speechlabel)), but I was too lazy to use it. In the end, I just stuck tiny scraps of Brailled Dymo tape on my spices and now I don't put cumin in my porridge by mistake. .

## Academic Qualifications.

I got my [PhD](https://purehost.bath.ac.uk/ws/portalfiles/portal/360721124/submit-final.pdf) from [the University of Bath](https://bath.ac.uk) in 2025, studying cylindrical algebraic decomposition, an algorithm in real algebraic geometry. As part of my work, I extended [QEPCAD-B](https://github.com/monotone-cad/qepcad-monotone), an open source cylindrical algebraic decomposition program written in C, to produce cells with certain desirable properties. 

My undergraduate degree is also in Computer Science. 

I went to school in Wales, which means i have a GCSE in Welsh --- I might even be able to remember some of the Welsh Braille code. 

I studied violin up to grade 6 (ABRSM) at the [Royal Welsh College of Music and Drama](https://www.rwcmd.ac.uk/) and also passed Grade 5 practical Musicianship, an oral equivalent to Music Theory, although I haven't picked up the violin for a while, so I'm very rusty now! I also started learning Braille music, I never got fluent, but I can read basic notation slowly.

## Previous Experience.

Before starting my PhD, I was a software developer at [Mayden](https://mayden.co.uk), a healthcare IT company based in Bath, where I worked as part of an agile development team building a web-based patient management system used by mental health practitioners. I worked with PHP, Slim framework, JavaScript, React, and SQL, including database schema design, as well as qualifying as a [Certified Scrum Master](https://www.scrumalliance.org/get-certified/scrum-master-track/certified-scrummaster). 
