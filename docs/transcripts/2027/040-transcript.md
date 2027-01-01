---
date:
  created: 2027-01-04
title: "Episode 40 Transcript - Head Games"
---

**Paul**
Happy New Year and welcome to the Bootloader. I'm Paul Cutler

**Tod** 

And I'm Tod Kurt. This month we're doing something a bit different in
celebration of the release of CircuitPython 11. We'll spend about five minutes
on a couple of notable things new to CircuitPython this year, and then a new
upcoming gadget and some mailbag responses. But still, all around thirty minutes
total. For detailed show notes and transcripts, visit thebootloader.net. Paul,
start us off.

**Paul** 

CircuitPython 11 was released on December 11th, and 11.0.1 followed up
ten days later. CircuitPython 11 has a ton of improvements, and if you didn't
read the release notes, we wanted to cover some of our favorite things from the
latest version. For me, the first one is PicoGame, and the PicoGame module is
created by Vladimir Smitka and has a ton of stuff to get you going for creating
games in CircuitPython.

One of the things CircuitPython is criticized for being a compiled language is
its speed. If it's too slow, you won't be able to write a game with any decent
performance, and that's where PicoGame comes in. Created for the RP2040 and
RP2350 series of boards, PicoGame is a C module for the game engine.

But you don't need to know C. It has pure Python helper libraries in
PicoGame_game and PicoGame_ray, and others that create a full game framework on
top of PicoGame. The framework handles everything: display, input, audio,
sprites, collisions, animation, text, menus, and more. Getting games to run at
30 frames per second in CircuitPython is more than possible now.

Vladimir created an extremely thorough website at PicoGame.MakerClass.CZ that
gets you up and running in no time. It walks you through what PicoGame is, how
it works, and a series of guides to get you going. It even includes a demo
Tetris game that you can play right in your browser.

I don't think PicoGame has been talked about enough. It could be a game changer
for CircuitPython, pun intended. I'd love to see more people creating games in
CircuitPython and publishing learn guides about those games.

Python is considered a fairly easy language to learn, and PicoGame, with its
helper libraries and documentation, is a great way for someone looking to make
their own games to get started.

**Tod** 

Yeah, this this is pretty pretty interesting. The fact that it's a a C,
it's a core C module means it can do things speed wise that you could never do
writing your own game engine in in in CircuitPython, and. It runs separately
from Display IO, which means it doesn't inherit some of the inefficiencies that
Display IO does to make it easier for you to do UI type stuff, which is what
Display IO was originally made for. So this is like a game engine that has a
concept of a frame rate that you set, and then you do a you know the game field
all that kind of stuff. So yeah, I'm very excited to play around with this.

**Paul** 

Yeah, the the demos and the guides are just fantastic. I really want to
see more people building on top of this because I think it opens CircuitPython
up to a whole different group of people that aren't using it today.

**Tod**

Totally.

**Paul**

What's your first one for us?

**Tod** 

So, one of the downsides of CircuitPython is that every non-core library
module that you import, like if you're writing proper object-oriented code, you
import various things that uses up the precious RAM that you have in
CircuitPython, which you don't really have much of because of the way Python
kind of does memory. For instance, on these newer ESP32 C3 boards, which don't
have much RAM to begin with. If you turn on Wi-Fi, you have only about 75
kilobytes of RAM to use.

And then if you import the the popular Adafruit underscore HTTP server library,
then you only have 25 kilobytes of RAM. It's it's that's not very much to have
much logic, let alone any like content for for your app, right? And this is
because the the modules, the the Adafruit HTTP server, have to be loaded into
RAM before they can be run.

And this is for the tokenized .mpy version of the library. If you're using a .py
file for your for your library, it'd be even worse because it basically has to
load it kind of twice in a sense. But with circa Python eleven, by default, core
modules in .mpy form will be imported from Flash using a ROM loader.

In quotes, if you can see my fingers, instead of being copied into RAM first and
then run. And the upside of this is, in practice, you save about fifty percent
of RAM. So for the case of Adafruit EGP server.

Which would use up about 50k. Now it only will use about 25k of RAM, and so this
makes these smaller microcontrollers like the ESP32C3 that are like really nice
and tiny and cheap, that were not very usable in CircuitPython, much more
usable. Like before, you'd have to use Arduino or ESP IDF, and now now you can
maybe do CircuitPython. You can try out this ROM loader stuff yourself by using
the mpy-cross command line tool that'll turn any .py file into a .mpy file.

It's basically a process of tokenization, and then you can just import that once
you copy it to a CircuitPython drive. And if you're loading non .py files, like
say data files, there's a new feature that uses the same technique called
storage .map_file. This means you can easily access a chunk of data on your
circuitpy drive as if it's an array in memory for your code.

If you've used C or C++ , you may recognize this as a memory mapped file. It's
very useful. It's commonly used for if you have like say a five terabyte file
and you're trying to load like load like scan through it.

Well, you can't load the five terabyte file into memory on your computer. So you
so you memory map it and then you can just access it and feels like it's all in
RAM, but it's actually not. You can do the same thing now in CircuitPython, but
with things like image files or bitmaps or whatever.

**Paul** 

I'm glad you covered this one because just reading the release notes, I
don't think that story really comes through. I know I didn't pick it up. And
that's really a big deal when you reduce the RAM usage on these smaller chips,
because it's it's very frustrating when you're trying to do something. Also, the
next thing you know is out of memory errors pop up.

**Tod** 

Yeah, yeah, it's it's something that you don't think you you should run
into because like by default these chips like oh they've got in the C3 has like
256 k of RAM and then the Pico has like 512 k bytes of RAM, but then you
CircuitPython uses up a bunch of that just to do all the stuff it does behind
the scenes for you like all the USB stuff and the Wi-Fi stuff, and so it adds up
quick. It adds up quick. So what's your next one for this time?

**Paul** 

There's a bunch of display-related changes in CircuitPython 11. A
long-requested feature is LVGL graphics, which stands for Light and Versatile
Graphics Library, and that's now available in CircuitPython with display I/O on
a few boards, including the ESP32-P4, which is a newer board, as well as the
ESP32-S31 and the Qualia ESP32-S3. LBGL is a free and open source graphics
library that includes everything you might need to create a GUI on a
microcontroller.

Some of the features in LVGL include building blocks for buttons, charts, lists,
sliders, images, and more. It also has animations, anti-aliasing, opacity, and
smooth scrolling. Like PicoGame that I just covered, LVGL gives you the building
blocks with excellent documentation to build on top of, and in this case, create
some interesting graphics and GUIs.

And I've linked to that documentation in the show notes. Other display
improvements in CircuitPython 11 include the ability to now use multiple
displays without a fixed limit, video support on the ESP32-P4, which is crazy to
me, and web workflow display mirroring. And you should also know that if you're
used to working with displays, the command displayio dot release displays is
deprecated and will be removed in CircuitPython 12.

You now use a deinit function to release the display

**Tod** 

this being able to support multiple multiple displays at runtime is
huge. Like you could before set a compile time variable when you're recompiling
the whole CircuitPython firmware to support really only two displays. There was
actually a bug where if you try to set the number to three or whatever,
CircuitPython would crash.

But but now the fact you can do it basically. At runtime, and you can just hook
up a bunch of displays, makes a lot of sense. Seems like it'd be easy to do, but
but there was a lot of behind the work sorry behind the scenes work had to be
done because there's a lot of there's a lot of efficiencies to be had if you can
assume sort of a default static display, and that was really key on the early
CircuitPython versions on the smaller boards.

So hey, now we can have lots of little OLEDs or lots of little TFT displays.

**Paul** 

Now someone can create the monster eyes that we see so often, but make
it cross-eyed because they can control the two displays at different times.

**Tod**

Totally.

**Paul**

What's your next one?

**Tod** 

So in addition to the already extensive USB device support,
CircuitPython can now appear as a USB audio device to your computer via the USB
underscore audio core module. This is in addition to the USB underscore video
module that's been around since CircuitPython nine, and similar to how the video
device appears as a normal display io display in your CircuitPython code, the
USB audio device appears as a regular audio device. So you can you can play
audio files or synthesize just like with any other audio thing you might do in
CircuitPython.

It means that if you have a decent I two S ADC module, you could build a class
compliant USB audio card in CircuitPython. In probably like twenty lines of
code, like these are these are things you'd have to normally buy for like a
hundred bucks. But now you can like make one.

You can customize it. Maybe you have built-in audio effects because
CircuitPython has audio effects. Yeah.

Another cool audio-related change is audio can now go out an out to an HDMI
monitor if you're using the Pico DVI module to display video using like a an RP
twenty forty RP twenty three fifty twenty three fifty chip, like a Pico or a
Pico two. So now a four dollar microcontroller board can output both audio and
video to an HDMI monitor. So it's like it's becoming a real computer.

In CircuitPython, just use the Pico DVI audio out function to get a normal audio
device. And so, coupling that, there are some numerous USB host mode fixes where
CircuitPython can talk to USB mice, keyboard, and other peripherals. And so, a
CircuitPython board with the right connectors, like an Adafruit Fruit Jam that
has USB jacks and then also an HDMI port.

Can become a pretty reasonable general-purpose computer, and the USB host fixes
were pretty key. Before the USB host stuff was pretty iffy in CircuitPython, it
would like work, but like ninety percent of the time, which is kind of
frustrating on a keyboard or a gamepad. But but now it's it's much much better.

**Paul** 

The Fruit Jam's been out for a year and a half, and it's interesting to
see how they keep building CircuitPython on top of that just to make it better
and better. I mean, it was a pretty powerful little mini computer to begin with.
Yeah, and this just makes it. Even better, yeah.

**Tod** 

As as as like we've seen from various projects from from the various
Adafruit folk, like John Park doing like amazing video game emulators, like
this. The the Fruit Jam board is incredible, but all that stuff has been done in
like Arduino or the lower level Pico SDK. But now we can do we can exercise the
board almost completely with CircuitPython, which is which is kind of amazing.

**Paul** 

But wait, there's more. And if your eyes glaze over from reading the
release notes, a couple of other things to call out in CircuitPython 11. There's
now five gigahertz networking support, assuming you've got the right chipset for
it.

Microphone support for the Fruit Jam and the ESP thirty two P four, USB camera
support on the Fruit Jam, and the bad news: the Broadcom port, which was the
Raspberry Pi single board computers, has been removed. And to save space, the
talk like a pirate language has also been removed. No more linking to that for
me on the annual talk like a pirate day on social media.

**Tod** 

Yup. Yeah it's it's um it's it's amazing that CircuitPython has native
language support for a bunch of different human languages and talk like a pirate
was sort of like a joke in a sort of exercise the idea. So you know.

It unfortunately caused caused a bunch of problems in the continuous
integration. Where like the CircuitPython would work great for all the systems
except for the ones that were built for for for talk like a pirate, right?
Because it you know made the made the strings the error strings too large or
something.

**Paul** 

One of the things you might have noticed is a lot of the stuff in
CircuitPython 11 is for that new ESP32 P4 chip. I've been on the waiting list
for what seems like months to get my hands on a Metro board with the P4 baked
in. And I'm I'm excited once it gets back in stock to get my hands on one to to
actually put some of this stuff into action.

**Tod** 

Yeah, I'm I'm I'm very amused by the ESP32 P4 because it's I think it's
like the first ESP32 that we all think of as Wi Fi that doesn't have Wi Fi.

**Paul**

Right.

**Tod** 

So every every ESP32 P4 board you see will also have another ESP32 on it
just to do Wi Fi and Bluetooth.

**Paul**

That's what it takes.

**Tod** 

Yeah, but I but I expect to see something like a fruit jam. At least I
would expect something out of Adafruit that's kind of like the fruit jam. Board,
but with ESP32 P4. Like I think the Metro is like the start, but I think there
might be something in the future, or at least I would expect because it's it's
such a powerful chip. It can it can drive like so much stuff.

**Paul**

Right. What's your next one for us?

**Tod** 

So as you can see from all these things, the rate of CircuitPython
development this year has increased enormously. Part of this is because of the
AI assisted debugging and testing that that all the core developers have been
have been using. But also, there's this new hardware in the loop techniques that
they've been using, where they've got these automated tests that not only just
do the just does a compile stage that you can do like on it with a GitHub
action, but they can do does it run on a whole phalanx of different real
hardware, like a bunch from like M4 chips to RP twenty forty chips to ESP thirty
two s, whatever.

They've got a whole bank of bank of things that get automatic tests whenever a
build happens. And then some of these hardware in the loop boards also have
sensors hooked up to them, so you can actually like do do the I squared C
commands that talk to this particular sensor still work? They've got other
hardware loop boards that speak UART, SPI, or I two C like a like a peripheral,
so they can they can see if the protocols that CircuitPython is spitting out
still obey the way they should, you know?

And so so this this has made. The ability to test things in CircuitPython a lot
easier. You're not really you're not really as scared like oh my god am I going
to break something?

So so a lot of the core developers have been a lot more adding new exciting
things. Like I think Pico Game is kind of a result of this this whole like new
way of thinking about CircuitPython. But all this means is that all these new
ideas can be tried and tested really fast.

But it means that the number of changes that we're seeing can be kind of
dizzying. It's it's kind of hard to keep track and and keep on top of all this
stuff. As me and Paul have been been talking about it.

But Frallyel, the next big thing you want to watch out for is the Zephyr port of
CircuitPython. Zephyr is a highly configurable open source real time OS, and
porting it promises to make future builds of CircuitPython for a wider variety
of boards more easily. Where basically, CircuitPython is being written to
Zephyr, and then Zephyr supports all the different boards.

And there's already some Zephyr ports. There's some Zephyr builds available for
some of the existing boards that CircuitPython supports. If you want to try it
out,

**Paul** 

yeah, try it out and get and test it and give them give them some
feedback. I know I interviewed Scott. I don't know four or five months ago when
we talked a little bit about Zephyr and we talked a little bit about hardware in
the loop.

And it's amazing to see how far it's come so fast. Yeah, it's just to your
point. It's just dizzying.

I hang out in the CircuitPython development channel on on Discord. And I almost
said IRC. It's been 20 years since I've been an IRC.

**Tod**

The new IRC, yeah, exactly.

**Paul** 

And you're right. You just see all the GitHub commits just coming
through, and it's like I can't even process, you know, what they're doing, much
less what's what's new and what's coming.

**Tod** 

Yeah, and and there are so many so many changes we didn't cover. Like
there's a bunch of cool new audio effect changes, just like fixes. But there's
been a ton of fixes, things that were. A little weird, like with color parsing,
with some of the ways of doing displays, like like colors more accurate, and
yeah, so it's just it's just amazing. There's just just a lot of a lot of really
good fixes that have happened this last year.

**Paul** 

Yeah, this has been a really positive experience, I think, for LLM
usage because you can see in in the commits, like Dan will say, Claude helped me
do this. Claude found this, but I reviewed it and that kind of kind of stuff,
and it's helped speed up development so much. So, tell us about your new
hardware dongle.

**Tod** 

All right, so I've I've one I've one sort of like sort of normal
bootloader topic this time, and that's that there is a new thing out going to be
coming out soon called the Frame Pico Two. It's a little square red dongle
looking thing that's made for the Framework laptop expansion ports. If you've
ever seen the Framework laptop.

It doesn't have ports the normal sense. It has these four little bays underneath
it that have recessed USB-C connectors, and then little cards, expansion cards
that you plug in if you want to have a normal USB port, or if you want to have
an HDMI port, or an audio port, or whatever. And so it's really great because
you can just like snap them in and out because it's actually just USB-C under
the hood.

And so the Frame Pico Two is a little dongle that works just like that, but it
contains an RP twenty three fifty style microcontroller like the Pico Two. And
so, as someone who's always had some microcontroller hanging off his laptop, and
sometimes that laptop is a framework 12, this is really right up my alley. The
Frame Pico 2 has a quick STEMICUT ports.

You can hook up any of the mini sensors or boards that are made with that
standard. And the group that makes it has already got some some code available,
so you can make the Frame Pico 2 be a FIDO or UTF secure key gadget. So, which
is like you know, if you're doing, if you need that stuff for your work.

But I see this mostly as a way to hook up sensors easily. The company Riskfruit,
the makers of the Frame Pico Two, are also releasing several quick base sensors
because I think that's what they think this thing's for going to be for too. And
they're also releasing Riskfruit IDE.

It's sort of like a web based version of Thonny. It's a MicroPython IDE, but
it's got full built in package management and firmware uploading to update the
MicroPython firmware itself. I really think that code. circuitpython. org should
take some of the notes on on how on how this this risk-free idea is set up
because it's it's pretty good. I've used it with a Pico, I've used it with their
board yet because the board is not out yet.

But the Frame Pico Two is also interesting to me because it uses the RP twenty
three fifty four chip. This is the same type of chip that's in the in the Pico
Two, but the Pico Two uses the RP twenty three fifty. The RP twenty three fifty
four has two megabytes of flash built into the chip.

This is this is what microcontrollers used to normally do: is have memory built
in, flash built in. But like more now, more days, things are going the way that
the way that the Pico works or the RP twenty three fifty works, where you have
to add a flash chip. In this case, Raspberry Pi is offering a a version of the
chip with the flash built in, and so the RP twenty three fifty four only costs
about twenty cents more.

Which actually makes it pretty reasonable. It's about the same amount of cost as
if you were to add the flash chip yourself, but it's so much easier to do to
deal with. The if you look at the board layout, they could have used a standard
RP twenty three fifty with a four meg flash chip, which is how the Pico Two
works.

But I applaud them for trying out this RP twenty three fifty four because I want
to see more small designs that have the flash chip built into the
microcontroller. The FramPico two and all their sensor boards are all open
source. Hardware Association certified on a CERN OHL license.

The IDE is licensed under the GNU Affero GPL. It's all open source. It's very
open.

You can look at the circuit designs now on GitHub and kind of see how they're
how they're done. Doing one of the nicest things for me is that oh, I'm like oh,
this kind of opens up the opens up the idea of me building my own little
framework expansion boards. And now I have a nice little outline in Keycat I can
use from their board.

**Paul**

Nice.

**Tod** 

But um, but they're launching on Crowd Supply soon. There's a link in
the show notes to the to the Crowd Supply and to the GitHub. But yeah, looks
like a pretty cool little board. I can't wait to try it out. I'm gonna back them
whenever it comes online.

**Paul** 

Yeah, that's a really really neat use to that framework part that they
use. So it's been it's been a while since you talked about the framework on the
show. How has your experience been been with it?

**Tod** 

Oh, it's great. I mean, it's um it's a it's it's their lowest cost
laptop. Like they've got.

Like mini laptop makers, they make the the low end, and they've got then the
sort of like premium end. This is their lowest end, their smaller one. Still is
super repairable and stuff.

And I've had to do nothing to it, which hardware wise, I just I just software
wise, I just update the version of of a Bluetooth that's on it. But but yeah,
it's it's one of my test machines. I've got it right here on my desk, off to the
side.

Sometimes I'll I'll take it with me and like do Linuxy, you know, on the couch,
which is great. Yeah, because like most of my Linux boxes are servers without a
without a display and without a GUI, and it's cool to see what Linux GUIs are
like, which I normally don't experience much of.

**Paul** 

If you visit the homepage to thebootloader.net, we have a link to
submit stories to us via email, and from time to time, listeners do. Here's a
quick run through of some of the submissions that didn't make the cut as their
own segment on the show, and I'm just going to put up front. I apologize if we
butcher any of your names.

Thank you for sending in the stories, and I'm sorry if we get it wrong. We'll
start with Manuel from Austria writes in about Part Buddy, which is built on top
of Solid Craft, which we covered a couple episodes ago. If you use Claude Code,
the API version, not the desktop version, or ChatGPT or local models, it lets
you describe a functional part, and the assistant asks for the measurements that
matter.

Builds real parametric CAD and checks it against your printer and materials
after every change. It's available for Mac OS or Windows, and we'll have links
to all of these in our show notes.

**Tod** 

Yep. And Pratyush writes tickets by Odbrick, which is a self-hosted
issue tracker that also includes Kanban board for engineering teams. It doesn't
require Docker and runs on Windows and Linux and is licensed under the AGPL
three point oh.

**Paul** 

Hridya, who is only fifteen, shares Kelvin, a PCB design suite written
in Rust and licensed under the GPL three point oh. Kelvin runs locally with the
GPU canvas and puts six different editors in one window, including schematic,
board, three D Gerber footprints and symbols. It can also open and save standard
KiCad 10 files and has 11 different importers for Altium, Eagle, EasyEDA, and
more. It's benchmarked at over nine times faster than the KiCad CLI and also
features MCP integration if you want to use AI with it, which is optional.

**Tod** 

Mike writes in about a tool at datasheets.pro/i2c-addresses that helps
in running an I2C scan. When you do an I2C scan, it prints the address, such as
zero x seventy six, and stops there. It doesn't tell you which chip answered.

And if you paste the scanner output into the datasheet. Pro website, it'll tell
you which chip sits at that address, each with its own source. It covers almost
fourteen thousand chips in total, with links to their datasheets and more.

**Paul** 

Yeah, that's one worth checking out. Just fourteen thousand datasheets
alone cataloged on one website is pretty impressive.

**Tod**

Totally.

**Paul** 

And then, lastly, is the Genesis Mini from AxioMeta. If you are someone
you know is looking to get into Arduino, I think this is worth checking out. The
Genesis Mini is a carrier board with an ESP32S3 with Bluetooth and Wi-Fi built
in.

It has four sockets where you can plug in what they call AX22 modules. There are
over fifty modules to choose from, and they let you build projects ranging from
music visualizers using a microphone to adding buttons, displays, motor drivers
to build a robot, LoRa modules, and more. It also includes AxioMeta Studio, an
AI-powered IDE where you can use natural language to build projects and still
see the actual Arduino code.

Starter kits start at seventy dollars, and modules range in price anywhere from
four dollars to seventy dollars. I'd say the average module is probably ten to
twelve dollars. And that's our show.

Thanks for listening. For detailed show notes and transcripts, visit
thebootloader.net. And until next time, stay positive.
