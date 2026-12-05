---
date:
  created: 2026-12-07
title: "Episode 39 Transcript - My Favorite Things"
---

Detailed [show notes available here](../../episodes/2026/ep033.md).

**Tod**

Welcome to the Bootloader. I'm Tod Kurt.

**Paul**

And I'm Paul Cutler. The show works like this: Tod and I have brought three
things to share, which we'll talk about for about five minutes each. Today we're
going to do it slightly different, as Tod is back from his annual trip to
SuperCon, which we cover every year.

We'll chat about a few of the interesting things at SuperCon, and then share a
couple more things after that. And make sure to stay to the end for our special
holiday buyers guide. Tod and I will share some of our favorite makers you
should check out this holiday season.

Tod, this was SuperCon's tenth year, and you had a chance to go and meet up with
friend of the show John Park and CircuitPython's lead developer Scott Shawcroft.
One of my favorite things to learn about is the SuperCon badge that they give to
each attendee. What did they do this year?

**Tod**

Yeah, so so for this year, the Hackaday SuperCon badge was a huge e-ink display,
a three-color e-ink display, black, white, and red. By huge, I mean like about.
I think it's nine or ten inches diagonal.

And if you've ever played with e-ink, you know that that's a pretty expensive
panel. And so we were all pretty flabbergasted to get this badge that is
basically the size of a sheet of paper. You know, almost eight and a half by
eleven in size, and we're meant to we're meant to wear it around our necks.

And it's like what, but but like these these e-ink panels are normally pretty
expensive. They're like like maybe I think eighty or ninety bucks. The story is
apparently there was a European department store going out of business.

Or otherwise had changed tacks, and some hacker sequestered seven hundred of
them to use to to give to Hackaday for free for for using as a badge. And so
these badges are meant to be, or these ink displays are meant to be price
displays, I think. And so they're not meant to be updated very quickly.

Whereas you know you can do fast updates on ink displays now, which is really
cool. These displays are not that. But having said that, some hackers by the end
finally got it up to like updated like two frames a second or something.

So the whole thing is basically just the big e-ink display, and there's a couple
of LEDs at the top that kind of let you know the status because ink does update
pretty slow. And so the LEDs give you a faster indication what's going on. And
it's driven.

If you just turn it over, you see that it's an ESP32 S3, which is capable of
Wi-Fi and Bluetooth, which could be really fun. And so this will this badge will
have a nice life. After the conference, whereas most badges, these technical
little electronic projects that are quote unquote badges, most of the time they
don't have much use after the conference, and they're kind of almost e-waste.

Whereas this could, this will be, and I think people already are turning it into
little status displays, like weather, weather boards or clocks or whatever. And
yeah, so the other cool thing is Elliot Williams, the I think he's the managing
editor of Hackaday. He's the one responsible for all the firmware for the badge,
and the firmware is all in MicroPython.

Which, as listeners of the show might might know, that CircuitPython is a fork
of MicroPython, so they're basically the same thing. And it's really cool to be
able to reprogram the whole badge just by connecting to it via USB serial port
and typing a few little you know REPL commands and making stuff happen. And so
yeah, it was a lot of fun.

It was also a lot of fun to see John Park and Scott Shawcroft at SuperCon share
the whole craziness of the conference with them.

**Paul**

Was it their first time there?

**Tod**

JP used to go more often. He actually held a couple of workshops like like five
years ago, six years ago. And Scott went to SuperCon, I think maybe six years
ago or so as well. But he had some small children, and that's been taking up his
time until recently. They're now to the point where he can actually leave the
house for an extended period.

**Paul**

Yeah, I remember those days well. On your recommendation, I watched one of the
videos from the main stage, which was "How to Rob a Bank Without Really Trying"
by Andrew Make It Hackin and Danner Cronice on Hackaday's YouTube channel. The
video starts off with a humorous take on how to rob a bank, and from there they
go into how to reverse engineer the dye packs that bankers insert into stacks of
money during a bank robbery.

It all starts off in 1962 when the first patent for a dye pack was given, and
goes through the history of how it evolved over time. Their talk was based on
the 1991 patent when bendable dye packs were created, making it easy to insert
into a stack of bills. There's a magnetic reed switch that's activated when the
teller lifts the stack of dollars to put it into the bank robber's bag.

When leaving the bank, the robber passes through an RF signal that activates the
dye pack. Ten seconds later, they had three goals for the project: document how
they work, bypass it by leaving the bank without setting one off, and their
third goal was to set one off. They walk you through the hardware they're using,
including which dye pack they ended up choosing and the matching transmitter
that goes with it.

They disassembled the dye pack and it uses dispersed red nine, the same
ingredyent used in military smoke grenades. And took a look at how the magnets
were installed, and it worked in whatever orientation the stack of bills is
laying. They then share their thesis of how it works, which raises more
questions, like what happens when you put the dye pack back on the base during
the countdown before it fires.

They hooked up an oscilloscope to measure everything during their testing. After
that, they dumped the firmware from the built-in microcontroller to pin
everything out. On the second attempt, they got the firmware, but magic smoke
came out because they had a couple pins swapped.

They did it again, and the third time was the charm. They fed it into Claude,
which built a decompiler view of the firmware to use as a reference. They were
then able to build a user guide, which confirmed a lot of their research.

They were able to use a Flipper Zero to power it for in-field testing and
successfully set it off. But could they bypass the RF signal so it wouldn't
explode? They tried a number of things that didn't work: a Faraday bag, a
Ruffles potato chip bag, aluminum, and a few others.

None of which worked. The creators chose the 1.6 kilohertz signal because it can
easily go through metal, which the hackers learned the hard way. Their last goal
was to set one off.

They played a video, and sure enough, they successfully set one off. And you
just see smoke billowing everywhere, along with their reaction. They turn the
camera onto the smoke, and it shows a backyard just covered in it.

They're working on a video for YouTube on the Make It Hackin channel, which will
go into a lot more detail of their experiments. I never thought learning how to
reverse engineer a bank's dye pack system would be interesting, but they were
engaging. It's a perfect example of the talks that you can see at SuperCon.

**Tod**

Yeah, they were. They were really entertaining presenters. And so, so this this
video is up right now.

One of the cool things is that most of the talks at Super at Hackaday SuperCon
are put online on YouTube almost like that day. But yeah, this one. One of the
things I never really understood or really kind of.

Realized about dyepacks is well, how how are they disguised? And it's like they
hollow out a wad of bills, you know the standard like sort of wrap wrapped wad
of bills you see in in TV shows and stuff. They hollow out a real one of those,
and in that cavity, they put the little gizmo that is the circuit board plus the
battery plus the dye pack, and then they put bills on each side to cover it up,
and then wrap it, rewrap it back up.

It's like wow. It's like that automatically increases the cost of the of this
dye pack thing to like whatever that stack of bills is. You know, if it's a
stack of twenties.

**Paul**

But if you recover the money from the bank robber, it's probably worth it.

**Tod**

Exactly. Yeah. The other thing, the other thing I was wondering is that like,
how do they trigger it?

You know, I always kind of thought that maybe there was like some person with a
little button that as the bank robbers run away, they just push the button and
the and the thing goes off. But no, this is like entirely. Based off of its
sensing that it's no longer on the special magnet plate, which keeps it turned
off, and then it's it went through the little magic radio field that's at the
door.

That is the thing that says the the dye pack has left the building unauthorized.

**Paul**

Yep, and ten seconds later, please explode, Biff.

**Tod**

Yeah, it's like pretty clever, and I can't believe that we have something like
this in the world.

**Paul**

What's your next one for us?

**Tod**

All right. So one of the other talks that was at the Hackaday Supercon was by
this fellow named Charles Charles Lore, who several years ago talked about this
really cool little chip called the CH thirty two V zero zero three. It's a it's
a very long name for a really cool little chip.

It's been since nicknamed the ten cent microcontroller because when it came out,
that's how much it was ten cents. So I decided a couple weeks ago, pretty much
on the on the tail end of SuperCon, to start learning this chip because he gave
a talk on this crazy video player he made using six using using this little
chip. He's in sixteen k of flash and two k of RAM.

So of course I made it into a learning site for myself. This this me learning
about this chip called Let's Learn CH thirty two V zero three. And programming
it is really fun to me because it's very much like the original Arduino from two
thousand and six, but it's literally hundred times cheaper.

For instance, the original Arduino boards were twenty eight bucks, and the Atmel
AVR eighteen Mega one six eight that was the MCU brains were four dollars.
Currently, the CH thirty two V zero zero three, I'll just call it the V zero
zero three from now on. Is currently about twenty cents in small quantities.

You can't really buy one; you have to buy like ten or something. And a simple
dev board with a programmer is about seven bucks. So you're you're all in.

You know, seven bucks in this thing versus twenty eight. Or if you're buying the
chip, it's like thirty cents. The cool thing about one of the cool things about
this chip, the V series R three, and really all the CH thirty two chips that
this company WCH makes, is it uses the RISC V open source core.

And this particular one runs at forty eight megahertz, which makes it four times
faster than the original Arduino. And it has all the built-in peripherals you
might expect, like UART, I squared C, SPI, timers, PWM, all that kind of stuff.
Like the chip in the Arduino, it doesn't have USB, so you program it with a
little programmer, a little seven-dollar programmer, or you can use an old ESP32
or an old Pico, turn those into into a programmer.

And just like the original Arduino, it's got only sixteen kilobytes of flash and
two kilobytes of RAM. But you can do a lot with that. You know, like the last
two decades of Arduino has shown you can do a lot with with just that.

And so, how do you program this thing? WCH, the makers of it, provide an IDE
that's on Mac, Windows, Linux. This your standard big, crazy IDE.

But I prefer to doing things with, you know, on the command line with Makefiles
and just text editors. And Charles Lore made a nice repository called CH32Fun
that has a nice open source implementation of an SDK for this chip and many
other CH32 chips, and Makefiles for doing really for doing really quick easy
builds. So you can get going using CH32Fun.

Like I was programming a chip in like about ten minutes. It was it was like like
this this this this repo is great. In a way, it's very similar to the open
source AVR GCC library, which is what made Arduino possible.

Like before, then it was really hard to program microcontrollers. It was all
very proprietary stuff. You had to use the compilers by the company.

But then, in like 2003, I think AVR GCC came out, which was a GCC, you know,
open source compiler for the AVR chips that were then used in Arduino. And if
you want USB on this little VZ03 chip, Charles has a bit bang version called
RVZ03USB. That essentially does USB by twiggling the pins in assembly really
fast the way USB needs, and this is almost exactly like VUSB, which was the AVR
based BitBang Arduino USB library that we used back in the day.

Like if you if you used the the Digispark boards from like ten years ago or the
original Adafruit Trinket boards, they also used VUSB. So you know it's it's
kind of like doing that, but nowadays. And so this this site I made, I decided
to structure it as a series of getting started steps that build on one another.

Sort of like a learn guide. This is all really notes for future Tod because I'm
going to forget this in a few months. And but but hopefully, hopefully I won't.
Hopefully I'm you know I'm building potentially some new products around this
chip, and so hopefully I won't forget it as quickly as I forget a bunch of other
cool new things that I was really excited about two months ago.

It's too early yet to talk about what it is exactly, but you can see maybe where
I'm headed if you look at the topics of the things I'm tackling in the repo,
like driving WS2820 NeoPixel LEDs, doing cathode sensing, acting as an I2S sorry
as an I2C peripheral. And so, if you are interested in doing some back to basics
microcontroller projects, programming things the way we used to back in the
early days of Arduino, try out this new chip, the the Visa Zero Three. It's the
basis for many other cool chips in the CH thirty two line.

They've got like ones that do USB, and there's a new one that the CircuitPython
developers are working on that has like a bunch of DSP functionality, I think,
or can do video or something. But these low end chips, you can get a five pack
of them on Amazon for ten bucks.

**Paul**

You can't go wrong at that price. It's pretty funny. The week or two after
SuperCon, that ch ch

**Tod**

thirty two v zero zero three.

**Paul**

Yeah, I can't even get that out. But the fun directory, I follow a couple dozen
people on GitHub, and it's like every other person was starring that repository
just based on that talk. So it must have been a pretty popular talk.

**Tod**

Yeah, it's it's great. And and then the the funny thing is, is that when he
demoed one of his first ch thirty two projects back like three years ago or
whatever. That repo used to be called ch thirty two v ch thirty two v zero zero
three fun, I think. But then, like as these other chips came out, and he and he
extended his SDK to work with all the different chips, it got renamed to
something much more easy to pronounce. Just the ch thirty two fun, thankfully.

**Paul**

Yes.

**Tod**

All right, Paul. What's your What's your next one for this time?

**Paul**

This next one comes courtesy of Les Pounder of Pimoroni. Unfortunately, his blog
is down for maintenance, so I can't link to the original blog post. But he
recently shared the Open Logi project.

Chances are you have a Logitech mouse hooked up to one of your computers, but
have you ever tried to use the installed Logi Options Plus software? Or more
importantly, have you tried to uninstall it? Anyway, their software lets you
customize how you use a mouse or keyboard, including smart actions, which lets
you automate multiple tasks with a single click or keystroke.

Action rings and on-screen overlay to bring up different tools with a click,
such as play, pause your music, system volume, screen brightness, and more.
There's also a selection of community plugins you can add. It also has some
webcam support to customize your Logitech webcam.

But it's heavy and bloated, and that's where Open Logi comes in—an open-source
alternative. It's written in Rust and released under the MIT license with
download options for Windows, Mac, and Linux. It's local-first and has no
account requirements and doesn't send any telemetry data.

Just like Options Plus, you can click a button and then bind an action to that
button, or easily update a TOML file with the actions you want to use. You can
also remap any button, set the DPI, create per-application profiles that switch
when you switch focus to a different app. Live device view: see your paired
devices with battery percentage and charge stats, and more.

And since everything is stored in a TOML file, it's easy to copy that to another
machine to use there as well.

**Tod**

Oh yeah, that's nice.

**Paul**

If you have a Logitech mouse and want a local-first alternative that doesn't
require you to create an account, check this out.

**Tod**

That sounds so great. I I got so scared away from the Logitech custom mouse
driver thing because I I use I love these. There's this wireless Bluetooth
version that has like multiple computer support that I use all the time.

It's just I just want the extra all the cool extra buttons to do something
different. And I tried a bunch of things. I tried the official Logitech one and.

Why do I have to make an account? You know, and then like it would, it would
like whenever I'd reboot my computer would tell me to like log back in or
whatever. And just like, come on, man, this is a mouse.

**Paul**

Yep. And Razer did it as well a few years back. You had to have an account.
There's just no reason for it. How much data do they need to harvest from us?

**Tod**

Yeah, and and like trying to get the Logitech stuff off my Mac was like
terrible. Like there's the official uninstaller thingy, but it actually kept a
bunch of crap in the boot up process, and that I would get little weird messages
in the logs and stuff about it. It's like, geez, come on, you guys.

**Paul**

All this was made just for you, then.

**Tod**

Yeah, totally, man.

**Paul**

All right. What's your third one for us?

**Tod**

I've been a loyal. Speaking of speaking of stupid things that require to make an
account, I've been a loyal but frustrated Autodesk customer for over two
decades. They bought Eagle CAD while a while back, like I think over ten years
ago.

This is a program that we all used back in the day for making schematic and PCB
diagrams, and they made it better. That's great. And around that time, they also
released Fusion three hundred and sixty, a lower cost parametric CAD system.

It was better than anything out there for the price. You know, it's like like
your options were you know pay the three thousand dollars for SolidWorks that
worked only on Windows. Or what you know, and so and so Fusion was was was
amazing at the time, but lately they've been sucking hard.

And thankfully, there's some relief from some open source tools. And here's a
list of a couple of a few of them, both for the professional and for the
tinkerer. So first, as you may know, Autodesk officially killed Eagle this year,
instead offering an Electronics tab inside of Fusion.

This works mostly, but is slow compared to Eagle. If you absolutely need Eagle
compatibility, then it's your only recourse. But please, I beg of you, if you do
schematics, use KiCad instead, or maybe maybe EasyEDA on the JLC site.

But what about like proper CAD, like normal CAD? I still use Fusion for CAD. It
was the low cost leader, and was it was mostly pretty good.

But lately, not so much. First, I got an email like just two weeks ago that the
price is going from six hundred and eighty dollars a year to twelve hundred
dollars. Mostly because of AI features, which it's like.

**Paul**

Who needs those?

**Tod**

Yeah, you know, if I want that, I want that in another way. I don't want to be
forced to have to have that. And it's got a lot crashier, where it'll just
beachball on some pretty easy parametric solves.

Like a really common thing is you have a filleted corner that you want then want
to put maybe a chamfer on on the bottom edge. And and we'll just beachball on
that. What?

And then last week, I discovered in Fusion Cloud, which is where all your
projects must be saved. You cannot have a local option for saving your files.
Some of the files from from some of my projects from 2024 are just gone.

They show up in the in the search list in the file list, but when you try to
open them up, it just says not found. So yeah, no. And so is there is there an
open source alternative? I've been learning FreeCAD off and on for the last
couple years, and it's gotten really good.

They've got a a parametric, what's called. They they have different sort of like
workspaces there that they call workbenches, and one of them is the parametric
CAD thing that's most like Fusion, and that's gotten gotten really solid. It's a
little bit different though.

I think it's based like its thinking is based off of maybe SolidWorks, and so it
works a bit different than the way that my brain works. But it's my long-term
pick because it's got all these other super robust features. That is, they've
been working on it for like twenty years or something.

But for now, there's this thing called Solid Craft. It's it's nearly perfect for
me at the moment. It works almost exactly like Fusion.

It's fully parametric with design history laid out in a very Fusion-like way.
Oh, and if just a as a parenthetical description, parametric means you can
assign variables to dimensions and stuff, and then you can just change those.
Those variables and the whole design will recompute.

And design history means you've got some way of scrolling back in time how
you've made the shape, so you can like go and change your mind and alter a shape
that's in the middle of the history. So, so that's what parametric CAD with
design history means. So, so the solid Solid Craft app, its learning curve is
very low for me because it's very much like Fusion, and I've already designed a
few little test enclosures for PCBs with it.

Seems to work. Also, unlike Fusion, all of your Solid Craft files are stored
locally.

**Paul**

Yay!

**Tod**

Yeah. Or you can use it in your in the browser, like Onshape. Onshape is kind of
the next next closest competitor to to Fusion right now.

It's got a pretty good parametric solver written in Rust, which seems pretty
fast. and the And the Rust solver is a separate GitHub project. If you want to
check that out.

It's a it's a port of some Nvidia solver equation thing. I don't even know. For
the app version, it comes with a CLI tool for the command lines, which is really
nice.

So you can use scriptable type stuff, and also you can enable from that CLI
tool, you can enable an MCP server so your LLM can can talk to it. So you can
ask Claude Code to design a 3D object for you, kind like the Part Forge project
we were talking about last episode. But unlike Part Forge, the coding agent
generates this parametric design history, so you can open up the file and look
at it as if it was designed over time.

You can actually scroll back in time and say, okay, I want these holes to be
this diameter, whatever, without having to specify that as part of the operation
when you're when you're when you're telling your cat your your LLM to do it.
Also, Solid Craft is fast. It starts up in about five seconds, where Fusion
takes like a minute to start up, which which is really frustrating when you just
want to like like look at something real quick, like open up this file and see
what it does.

It seems like a real winner. If you are paying for Fusion, I recommend checking
it out. Also, check out FreeCAD, which has CAM support.

Which which Fusion has has a lot of CAM support as well. If you're talking to a
machine to mill out an object out of out of metal or whatever, whatever,
SolidCraft has no CAM support as far as I can tell. But yeah, I'll update
everyone on the Discord or maybe on the show in a few months as to whether or
not I finally kicked my Fusion habit or my Autodesk habit entirely.

I would love to stop paying Autodesk every every year. All right, now for the
more casual CAD use, you might have used Tinkercad, which is another Autodesk
product. It's useful for those just getting started in CAD, or like I do, if you
want to quickly bang out something for 3D printing, a little enclosure.

You just want to like, you know, it's a box. You just want to pop some holes in
it or something. It's fast and friendly, but it's under the Autodesk umbrella,
so it's encumbered by all that account requirements and storage storage of your
files only in the cloud, etc. But there are two projects that both Paul and I
found over the last open source projects that are great alternatives to
Tinkercad.

One is called DabbleCAD, and one is called Layerling. DabbleCAD is a
downloadable app that runs on your computer on Mac or Windows, and I think
Linux. And it's immediately familiar to you to your CAD users.

Looks almost exactly the same. You pull out basic shapes from a toolbox, move
them around, scale them, rotate them, whatever. Group them together in ways to
make more complex shapes, and then export to STL, 3MF, or whatever.

Unlike Tinkercad, DabbleCAD has a laser and a CNC tab for turning these shapes
you create into something you can laser cut or CNC. Normally, this sort of CAM
aspect is an expensive add-on, and you need to know like a proper CAD package to
do it. So it's really fascinating.

This is just part of it because, yeah, you know, laser cutting is actually
pretty simple. It's just like kind of two D printing, and certain kinds of CNC,
like stuff you might have in a makerspace, is also pretty easy. So I'm really
curious to see how how makerspaces end up using this.

I'll have to talk to Crashspace, my hackerspace, to see if they're using it or
not. And then there's layering. It's a it's a slight rethink of Tinkercad UI.

It runs only in your browser, but I like it. It's uh it has welcome additions to
the concept of of the Tinkercad process. Like you can do modifications to shapes
like fillets, chamfers, and hollowing out.

And that means you can just start with a simple box and then use the hollowing
out and or sorry, simple cube, do a hollowing out to create a like a little
container box, and then use the fillets and chamfers to create to put some
rounding and edges to it to make it look like a professional thing. And so just
in a couple clicks, you've got something that looks like a real product almost.
Also, Layerling can output step files, which are proper objects, vectorized
objects.

Meaning it's more easy to transfer that into a professional CAD system. If you
wanna like use use Layerling as like a sketching tool and then use a CAD product
to finish it up. Unfortunately, both Tinkercad and DabbleCAD only export the
meshes like STL and 3MF Now, in Layerling, your designs do live in the browser,
but in local browser storage, like they're they're not put up to a server. And
you can easily back up and restore your entire set of Layerling designs with a
single click. So we are almost free of Autodesk.

Maybe, hopefully, please. And so far, to me, all these tools are really, really
highly usable. They're all open source, so we can see how they work, and all the
files are stored locally without any cloud storage or account.

**Paul**

So, when I first got a 3D printer, it was Fusion that I turned to to start
learning CAD. And even a couple years ago, I found the performance terrible. So
I tried FreeCAD, and at the time, I need to go back and see if they've updated
it.

They didn't have a colorblind mode, and I'm very colorblind.

**Tod**

Oh no!

**Paul**

And they had red on one axis and green on the other, and I'm like, I just can't
see that.

So I started with Onshape, and that's kind of where I learned CAD because it was
free for hobbyists, but you got to store all your projects as open source or
open to the world, which was fine. But SolidWorks is it's it's multiple
operating systems. I installed it on a Windows box.

It works great there. Got it on my Mac now, so that might be my new go-to.

**Tod**

Oh, right on, right on. Yeah, not SolidWorks, but Solid Craft.

**Paul**

Oh,

**Tod**

yeah, yeah, yeah. They they might need to change the name because I've also made
this mistake when I described it to someone else.

**Paul**

Yeah, SolidWorks is a commercial, very expensive.

**Tod**

I think only CAM software.

**Paul**

Yeah. Solid Craft is free and open source.

**Tod**

Yes. Yes.

**Paul**

Got it.

**Tod**

Yeah, how many how many permutations of the words like you know property of
object and what one does with an object?

**Paul**

But naming things is hard, so you know, yeah, they get a pass on that.

**Tod**

Paul, what's your last one for this time?

**Paul**

Tis the season to think about your holiday projects, and I have just the one for
you. Cheerlights is a free IoT project celebrating its 15th anniversary. All
installations of Cheerlights around the world sync to one color by anyone
sending a Cheerlights command over BlueSky or Discord.

It all started back in 2011 when Hans Scharler went to the home improvement
store Lowe's in Pennsylvania and saw their wide selection of Christmas lights.
He spied a 29-foot string of lights from GE that included an RF remote to
control them from a distance. But they were 89, and at that price, it gave him
pause.

But he started thinking: what if all the houses on his block were synchronized?
The city, the world, the internet could keep lights in sync. So he bought two
sets of the G35 color effects lights and got to work.

Using an Arduino, he was able to bypass the RF remote control and use the IO
Bridge web gateway to send color commands to the lights from a web API. A year
earlier, he had created the ThingSpeak IoT platform, and he hooked the lights up
to that and used it to save a color name. Now his lights and his friend's lights
would check the ThingSpeak channel and set themselves to the color in that
channel.

But his real goal was having millions of lights in sync with each other, and
that led him to Twitter. I refuse to call it X. And he wrote a program in Ruby
that read the Twitter firehose feed, searching for any tweet that mentioned
Cheerlights in the text, and would save the color in that tweet to the
Thingspeak channel. From there, he created a community around Cheerlights by
sharing videos on YouTube, creating a website.

It included tutorials, and he open sourced everything on GitHub. And then on
December 3rd of that year, Matt Richardson covered Cheerlights in an issue of
Make Magazine, and it's only grown from there over the years. You can now send a
color using Cheerlights Discord channel or Blue Sky, and everyone's Cheerlights
all over the world will sync to that one color.

You can create a Cheerlights project using WLED with no code. You can use your
own ESP32 using the Cheerlights ESP32 firmware. You could use a Raspberry Pi
Pico with MicroPython and Arduino using the Arduino library for Cheerlights.

There's also Python, MATLAB, Home Assistant, and more. The build page shows a
number of different photos to inspire you. From a string of lights shaped like a
Christmas tree, there's a mag tag, tree ornaments, and more.

So if you have some lights and a microcontroller, you know what you have to do
this holiday season. And congrats to Hans and everyone who has contributed to
Cheerlights over the last fifteen years.

**Tod**

Yeah, that's so amazing. That's uh, it it it was one of the first really
interesting. Sort of programmatic uses of Twitter is it like?

Wait, why are people just saying hashtag Cheerlights Green or whatever? You
know, and and then you learn that like, wait, if I tweet this, all these lights
will change, right? And so yeah, so everyone like that was it was one of the
first first hacks people did with with the my little Blink One gizmo was hey
look I hooked it up and to Twitter and now it's showing up the the cheerlight
stuff.

**Paul**

Oh nice.

**Tod**

And so yeah, so I mean, it's it's like once you get an RGB LED hooked up to any
microcontroller, I think it was kind of like the rite of passage of like, well,
how do I get Twitter hooked up to it? You know, now thankfully, I think it's
easier to hook up to Blue Sky than it was to Twitter, but probably I think even
easier to hook up to Discord.

And it gets you, it gets you thinking about like, oh, I'm being social because
I'm I'm on the Discord, but actually I'm not on. It's like my little. My little
Arduino with an LEDs on on the Discord.

**Paul**

So, speaking of holidays, if you haven't completed your holiday shopping over
the Black Friday weekend, we wanted to take a minute and highlight some makers
and friends of the show who are out there making cool stuff. We've got links in
the show notes to each, and check them out for gift giving for your favorite
people. First up is Jason Coon of Evil Genius Labs, who describes himself as a
purveyor of finely handcrafted pixels. He's got almost two dozen products that
range from light-up pucks and circular discs to LED cubes. A lot of the designs
are built on the Fibonacci sequence, and last month he published a series of
articles on why he uses the Fibonacci sequence in his designs.

**Tod**

So this the next one is Joe Long with Hacker Boxes. So you want a monthly
subscription box where every month you get a a cool electronic project to build?
That's what HackerBoxes.com is. Joe Long has been doing Hacker Boxes for several
years now, and you can see what the past boxes are like. You can even buy some
of them.

Each box has a great main project or maybe two smaller projects. Some of my
favorites are Mesh Deck, a Hacker Box where you build a BlackBerry like mesh
tastic node. Or the orbital box that used five round TFT displays to make a
Wi-Fi clock and status display.

Or the synth box that remixed a couple of my Cap Touch synth board designs to
make your own little synthesizers. So since some of the boxes are in stock, if
you want a specific one, or maybe if you want like to get one that you already
have one of because you thought it was so cool, because you want to you know
maybe build it for a friend or give it to your friend. But each is a new
project, and it's of a topic that you might have heard of, but maybe you didn't.
So you get to maybe learn about a ham radio some month because you turns out you
can build some ham radio stuff.

Each box also comes with an accompanying instructable and an unboxing video to
help you get going. And they're currently on sale for the holidays.

**Paul**

Cooper Dalrymple, aka Relic Se, is another friend of the show, and he has a
Small Run shop. There you can find a carrier board for a stereo audio codec with
CircuitPython support, or an Atari twenty six hundred adapter to program your
own games, and a couple more items in his store.

**Tod**

Yeah, and Cooper has been one of the ones doing a lot of the cool low-level
audio stuff for CircuitPython. So if you do audio stuff in CircuitPython, help
him out. Next up is Kevin Capuccio with the Jumperless.

The the Jumperless is like a magic solderless breadboard where you don't even
need wires to hook things together, and every connection point has an
independent RGB LED behind it. We interviewed Kevin back in the bootloader
episode fourteen back in twenty twenty four I think about his then new
Jumperless V five, and it's astounding how much technology is packed into what
looks like a standard solderless breadboard. It's a bit pricey, but can be an
indispensable tool for researching or diagnosing electrical circuits.

**Paul**

Seth Kerr runs Kavrous Technologies, whose long-term goal is to launch a
U.S.-based drone company. He's got a number of dev boards, including an FPGA
Feather, some boards based on the RP2040, and my favorite, a Pixel Wing with a
built-in ESP32 S3 and 5 by 10 addressable RGB LEDs.

**Tod**

Hey, that would be a great cheerlights display.

**Paul**

Yes, it would.

**Tod**

Next is Juan Gutierrez, also known as Embedded Junkie online. He's got
embroidered these embroidered things, patches and stuff. He's a long long time
member of Crash Space, my local hackerspace.

And along with his electronics projects, he has a computer controlled embroidery
machine that he uses to design these cool nerdy patches. That you can buy right
now from his Etsy shop. Want a high quality Raspberry Pi embroidered logo?

How about a Christmas Moo Deng hippo, or or Rocky from Project Hail Mary? Going
amaze, amaze, amaze. Each patch comes with a sewing kit to affix to a jacket or
bag.

They look phenomenal.

**Paul**

If you're looking to get a maker a new T-shirt, let me recommend Gray and Slate
Haberdashers and their store on Small Run. These shirts feature hand-drawn
circuits, components, chips, and more. From the Ashwa logo to keep calm and make
stuff, and my favorites, hand-drawn boards like the Field Guide for Adafruit
boards that features the Metro Fruit Jam of Feather, QT Py, and more. And last,
but definitely not least, check out Tod's Small Run store for fun little synth
projects to get for your favorite person.

**Tod**

Thank you, thank you.

**Paul**

And that's our show. Hopefully, you haven't finished your holiday shopping, and
now you have some ideas. But for detailed show notes and the transcript, please
visit thebootloader.net. Until next time, stay positive.
