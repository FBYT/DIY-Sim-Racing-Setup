# DIY Sim Racing Setup
Official repository for all the codes, updates and design ideas of my Sim Racing Setup built from scratch. Note that most parts are built from 17mm(or 5mm in some cases) of spare unused wood that I had lying around. All the images, codes, and designs are included in separate folders. If a video is mentioned, you can click the thumbnail image to go that video.

## Wheel
The Steering Wheel was a simple build, but rather taxing for since I lacked any power tools. I started with a random template from the internet and some guides about the dimensions. After that, I opened up illustrator and drew my own design. It took a few tries but I eventually came out with a simple and working design.
<p align="center">
<img width="404" height="416" alt="image" src="https://github.com/user-attachments/assets/e2e2f4e7-2d62-4810-9c36-7597dbf0e4a0"/>
</p>

Cutting was the hard part. As I mentioned before, I had zero access to any kind of power tools. Although I did have access to woodwork shops near me, at the time I didn't think this project would become this big so I didn't really want to bother them with this little thing of mine. 

So, I brought two handsaws(small and large) and a hacksaw blade(just the blade as I short on money at the time) and got down to work. I started by cutting the wheel out of the board I had glued the paper design into, using the hacksaw blade to make cuts before using my handsaw to cut along that cut. The circular shape made it harder but I was able to manage. I sanded it down as best as I could before moving onto the inner ones. 

This part stumped me as for a good while I didn't know what to do. A handsaw wouldn't be of any use here unless I cut the outer rim, which risked the whole wheel breaking into two and I didn't want that after all the effort I had already put in. Desperate, I came up with a plan. A screwdriver and a hammer. First I made holes along the lines of the cutout, then I forced the part out with sheer force(my chair + bodyweight + A knife to sometimes deepening the cuts. This took way too much effort). Thankfully, at the end the wheel came out in one piece and I sanded the inner parts to smoothen it the best I could.

<p align="center">
<img width="200" height="200" alt="image" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Initial%20Wheel%201_.jpeg"/>
<img width="207" height="236" alt="image" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Initial%20Wheel%202_.jpeg"/>
<img width="200" height="235" alt="image" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Initial%20Wheel%203.jpeg"/>
</p>

To strengthen the wood(according to Gemini so forgive me if it's wrong) I mixed water with fevicol glue and soaked the wheel with the mixture, letting it dry overnight. I then colored the wheel black and inserted M6 50mm bolts around the center while covering the center M8 hole with a bottle cap(that can be unscrewed if needed) which I glued a GT logo on for design sakes. I finished the wheel by wrapping it with black and red electrical tape, purposefully keeping the design on the outer part.

<img width="400" height="392" alt="image" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Finished%20Wheel_.jpeg"/>

The bolts were installed to latch onto a custom wooden hub.

<img width="325" height="305" alt="image" src="https://github.com/user-attachments/assets/bb71ce3b-7f20-444b-a075-c1d488883c46"/>

## H-Shifter
This is actually what this whole project started with. Manual cars always fascinated me(Also, I was watching Initial D at the time of building this). Since I didn't have access to one I thought of trying to craft one myself. So, I brought some limit switches, and Arduino Leonardo and got down to work with some leftover PVC Board I had.

This is where I have to give credits to a YouTuber called "Tech at Home". His tutorial is what I followed to build my first Prototype of the 6+1 H-Shifter.

<a href="https://www.youtube.com/watch?v=YgJBAJG--uY">
  <img src="https://i.ytimg.com/vi/YgJBAJG--uY/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLC62H9pjLCCInq519IwXTq-3I48Dw" width="400" alt="DIY 6 speed H-Shifter tutorial" />
</a>


My Prototype(Note, this picture was taken after I had already built my current version):

<img width="320" height="320" alt="H-Shifter V1" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/H-Shifter%20V1.jpeg"/>

The idea was simple. A simple square structure with a custom PVC U-Bracket held via two L-Brackets that followed the stick and helped it click into place via two metal clips. The top PVC board would have the H pattern with limit switches installed underneath in such a way that when the stick clicks into place, the switch at that gear position would be pressed. I connected the switches to an Arduino Leonardo(programmed with a simple code) and it was done!

However, this design came with quite a few issues:
<ol type="number">
<li>The structure was very loose and flimsy. Shifting each time caused it to bend slightly and be at risk of breaking(which it did a few times).</li>
<li>The clicks were inconsistent. At each gear, the stick clicked in somewhat different and sometimes didn't travel all the way. Though I did edit the prototype to make this better it still was a clear issue that drove out the immersion.</li>
<li>Hard to keep still. It didn't have any latch or clamps attached, so I would just trap the bottom board under my desk to keep it still. This resulted in the shifter being in a very awkward position too.</li>
<li>The centering spring was too loose.</li>
<li>At the time the design lacked a shifter knob.</li>
<li>Plainly speaking, this looked bad aesthetically as well.</li>
</ol>

I actually didn't touch this H-Shifter until after I was done making my first pedals and Wheel base prototypes. But when I did, I developed it into a proper version 2:

<img width="310" height="405" alt="H-Shifter V2" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/H-Shifter%20V2.jpeg"/>

This already fixed several issues. The box was made of solid wood so it was much more rigid. I replaced the center spring for a stronger one which made the feel better. Instead of running wires directly to the Leonardo, I attached an RJ45 connector on the Arduino Leonardo and the shifter for better connection. Aesthetically, this version looked much more appealing. 

However, despite solving some, a lot of the issues still remained. I had changed the style of the clips, moving from two clips that changed positions to an individual clip for each gear slot. But the clip inconsistency was still there, and sometimes the clips snapped off due to it being held only by glue underneath. The placement was still an issue. The wiring underneath was very messy and disorganized, often getting twisted when the stick moved around, causing some connections to sometimes snap open on their own.

<img width="257" height="456" alt="H-Shifter Old Wiring" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/H-Shifter%20Old%20wiring.jpeg"/>

This lead me to develop the third version:

<img width="317" height="399" alt="H-Shifter V3" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/H-Shifter%20V3.jpeg"/>

Now, granted, this version looks less appealing than the last, but actually is much more practical. This shifter clamped directed to my chair and was useable in proper position. For the clips issue, I at first thought to bring back the two-clip design from V1, but ended up not doing that(hence the hole in the wall). Instead, I changed their position. 

In V2, the clips were glued above the switches and resulted in them snapping off when I clicked the shift stick in too fast/hard. But now, I changed that to settle the clips under the switches. So, when the switches are screwed in, they automatically clamp the clips down hard. I also streamlined the wiring underneath, making it much cleaner.

<img width="257" height="456" alt="H-Shifter New Wiring" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/H-Shifter%20New%20Wiring.jpeg"/>

But, this version carries a few issues I would say:
<ol type="number">
<li>Since it is screwed directly into my chair, it's inefficient and has become loose due to screwing it in and out a bunch of times already.</li>
<li>Aesthetically it looks bad.</li>
<li>The spring still feels a bit loose.</li>
</ol>
I plan on improving this in the near future, but for now this is what I'm working with.

## Pedals
This was arguably the most physically demanding part I had to accomplish. As mentioned before, I did not have any access to power tools. Just basic handsaws and a hacksaw blade. So, I had to put in a whole ton of effort just to cut out the parts I needed. For the pedals I watched several videos. Since this was the most ergonomically challenging part, I had to find a design that worked with the limited resources I had(I didn't plan to use 3D printing cause I thought online 3D printing services would be too expensive😅). Two videos stood out to me.

<a href="https://www.youtube.com/watch?v=44LWekyILmk">
  <img src="https://i.ytimg.com/vi/44LWekyILmk/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLAYTh2fv0IdfhtYtt868ctOBN-HLg" width="400" alt="DIY Sim Pedals tutorial"/>
</a>

This one by "CNCDan".

<a href="https://www.youtube.com/watch?v=5Pex7cJlhsA">
  <img src="https://i.ytimg.com/vi/5Pex7cJlhsA/hqdefault.jpg?sqp=-oaymwEmCKgBEF5IWvKriqkDGQgBFQAAiEIYAdgBAeIBCggYEAIYBjgBQAE=&rs=AOn4CLAgGmmGHGbaAFMyJcboHXoxKC-QYw" width="400" alt="DIY Sim Pedals tutorial"/>
</a>

And specifically this one by "DAZ Projects". This video is what inspired the design of my own pedals while the first video gave the idea for the loadcell brake pedal and the code for functionality. Since, I had an H-shifter I decided to go with a 3-pedal design, obviously. I also wanted the feel to be as accurate as I can make it. I worked on this with spare pieces of wood I had lying around the house, which included some 17mm boards and a 5mm small sheet.

<p align ="center">
  <img width="271" height="223" alt="image" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Pedals%20V1%201.jpeg"/>
  <img width="250" height="186" alt="image" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Pedals%20V1%202.jpeg"/>
</p>

I have uploaded the designs here. But I do recommend checking out the actual videos to see a more accurate representation. Since I used only a hacksaw blade and handsaws, I avoided unnecessary extra cuts that was there for aesthetic purposes. The springs I used were solely based on feel rather than knowing their strengths, since I sourced them out of workshops and local stores that didn't have a label on them, so some discrepancy probably exists about the tightness.

<img width="269" height="375" alt="Throttle" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Throttle.jpeg"/>

For the Throttle/Gas, I went with a single extension spring to keep it light and used a potentiometer to track how far it's been pressed. Initially, I planned and used a hall effect sensor. But the travel was too small, so I swapped to a _B10K potentiometer_. I made this using the 5mm sheet as I presumed the force applied would be less compared to the other two pedals.

<img width="246" height="400" alt="Brake" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Brake.jpeg"/>

For the Brake, I decided for the best feel to go with a load cell pedal. I made the structure out of the 17mm wood, but cut the thickness in half to make it a better fit. I did use a 200kg loadcell at first, but got scammed with a faulty one so I bought another 100kg loadcell and paired it with an _HX711 Amplifier_ to boost the load cell signals into a readable value. For some reason, I couldn't find a rose joint locally or online for a good price, so I made one from wood, and somehow it's still holding on strong(despite looking like it's already split in two). 

I used an M8 thread rod from the joint through a spare _25GA 370 Series DC Gear Motor Mount_ I had and hooked an almost compressed weak spring first in an attempt to simulate the low force before hitting the strong spring and stopping at the washers for the hard stop at the end. I do realize that some kind of bushing would've been better, but unfortunately I wasn't able to find any affordable options. The brake does feel a bit stiffer than a real brake, and, in a car, the brake gradually stiffens. But due to how I designed it, the force feels almost uniform until the spring fully compresses into a hard stop. But still, I was more or less satisfied with the feel.

<img width="280" height="247" alt="Clutch" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Clutch.jpeg"/>

For the Clutch, I followed a similar structure to the Gas Pedal, but switched to two extension springs in parallel. This doesn't give me the over-center feel of an actual Clutch but it does make it noticeably stiffer than the throttle for better immersion. Since the clutch acts more like an on/off switch, I swapped the potentiometer for a _SS49E Hall Effect Sensor_ with a N52 neodymium magnet located at the rod that holds the springs.

My biggest mistake here was presuming the Clutch would face lesser force than both the Throttle and the Brake, when in reality it faces a big amount of force when shifting gears in a race really fast cause of having to slam the clutch multiple times. Because of that wrong assumption I made the structure out of the 5mm wood, which is why it broke a few times and I had to reinforce it a few times. Currently, I don't have the wood to change it. But when I do, I might probably swap it out.

Also, I made the base of each pedal out of 8mm thick PVC Board and screwed them down on a piece of 17mm wood board with proper spacing(Again, this is based on feel and comfort rather than actual distance between pedals from a real car).

Overall, I connected everything to an RJ45 connector and used the code from the first video(Thank you CNCDan) with an Arduino Leonardo for simulation. You can find the code I use currently [here](./Code) [Last updated around November 2026] 

It took quite a bit of tweaking as I did face quite a few issues with ghost signals, load cell not working, signals leaking and mixing etc. But, after some effort, I managed to get it just right. I went for a black and red aesthetic look, because I like those two colors, along with an attempt to draw on a stylish GT logo, which I failed at but thankfully didn't turn out too bad. Finally, I used some more spare wood to properly prop up the pedals in the right angle and it was done!

<img width="321" height="279" alt="Pedals V2" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Pedals%20V2.jpeg"/>

So far, known issues of this are:
<ol type="number">
  <li>The weak Clutch structure.</li>
  <li>The reliability of the custom rose joint.</li>
  <li>The Throttle potentiometer eventually wearing out from use and introducing drift.</li>
</ol>

But it has been holding great throughout the many times I and several others have used it, so I plan to keep it unless something actually breaks.

## WheelBase
This was probably the most interesting, yet also frustrating part of this entire build. My first plan for this was simple and really cheap. I was inspired mainly by a YouTuber named "ZUDU MaLLi" from this video:

<a href="https://www.youtube.com/watch?v=07ToewIZJbE">
  <img src="https://i.ytimg.com/vi/07ToewIZJbE/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLC083XNZgnzIGjZ3E1v3n2gGagr-g" width="400" alt="DIY Sim Wheel tutorial"/>
</a>

My blueprint:
<p align="center">
  <img width="375" height="375" alt="Sim Wheel Blueprint" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Blueprint%20of%20Sim%20Wheel%20V1.jpeg"/>
</p>

The design and idea was simple. The Arduino for my pedals and shifter would sit at the top left. An M8 threaded rod would be held up by two 608ZZ bearings. Two RS775 motors would be connected to that rod to simulate force feedback. But RS775 motors have very low torque of about 0.2Nm. So, I added GT2 pulleys, 80-20 tooth to give me a ratio of 1:4 and multiplying the torque to 0.8Nm, totaling 1.6Nm. To power those motors I used a 12 Volts 20 Amps SMPS plugged directly into the wall. 

A BTS7960 would control the two motors, connected to an STM32F401CCU6 black pill board with the EMC software pre-installed. Of course, I didn't forget cooling, so my idea was to use 4 fans as I planned to enclose the setup. Two directly on top of the motors, one set as exhaust on the top right, and lastly a small one on top of the BTS7960 incase it got hot. 

To read the wheel positions, I used a _LPD3806-600BM-G5-24C - 600 P/R, 2-Phase_ rotary encoder. This one was the odd choice since the most obvious choice should have been a magnetic encoder, something like the MT6701. But, in all honestly, back then I didn't do my research properly so I ended up making that expensive mistake and decided to stick to it. But, I did add another 80-20 tooth pulley to multiply the PPR to 2400 instead, which gave the simulation plenty of room to calculate my wheel positions. The Hub I made earlier would be bolted to the M8 rod and the wheel would be slotted in nicely. Overall, it came out like this:

<p align="center">
  <img width="375" height="375" alt="Sim Wheel V1" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Sim%20Wheel%20V1.jpeg"/>
</p>

And it worked! I was able to play Assetto Corsa smoothly with it. But, as I tested it, I found several issues and things I did not like:
<ol type="number">
  <li>The FFB was actually really low and I barely felt anything.</li>
  <li>The bolt clamping the hub to the rod would come loose often and the hub would slip, resulting in the wheel loosing further FFB feel.</li>
  <li>The weight was too light and the board would sometimes lift up from the desk when turning the wheel.</li>
</ol>

I was actually kind of disappointed as I expected those high snapping forces when a car crashed, instead I was met with a wheel that moved less than an inch. The only thing I barely felt were tiny vibrations. So, I went to YouTube once again and came across a Direct Drive wheel. Mainly, two videos from "CNCDan" (once again, thanks) and "Visal vyasan" inspired me to make this:
<p align="center">
  <a href="https://www.youtube.com/watch?v=X-Dd3wjQ4uM">
    <img src="https://i.ytimg.com/vi/X-Dd3wjQ4uM/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLCRTl_h93-kD8ElkFMM0JIjP8AZ9g" width="400" alt="DIY Sim Wheel tutorial"/>
  </a>

  <a href="https://www.youtube.com/watch?v=VL34nnuZUFQ">
    <img src="https://i.ytimg.com/vi/VL34nnuZUFQ/hq720.jpg?sqp=-oaymwEnCNAFEJQDSFryq4qpAxkIARUAAIhCGAHYAQHiAQoIGBACGAY4AUAB&rs=AOn4CLDGoi9q1y6POJMcO5K2-J4FV-8CCg" width="400" alt="DIY Sim Wheel tutorial"/>
  </a>
</p>

My blueprint:
<p align="center">
  <img width="375" height="375" alt="Sim Wheel Blueprint 2" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Blueprint%20of%20Sim%20Wheel%20V2.jpeg"/>
</p>

The idea was to use a hoverboard motor to give me that torque I so badly wanted to experience. Unlike V1 however, the final outcome became quite different from my planned blueprint.

The hardest part for me was actually finding a hoverboard motor and the board I needed since these two parts were not locally available and online prices for them were ridiculously high. Thankfully, after quite some back and forth I found a used hoverboard motor online for a reasonable price. The cheapest controller I found, namely the ODESC V4.2, I had to import and ended up costing me a lot anyways.

This is where I ran into an issue again. I did not have power tools, so I couldn't modify the motor where I needed. Thankfully, a workshop near me agreed to help me with that task. So, I sat down and finally researched on 3D Printing Services, finding them cheap enough to print the front shaft([Motor Mount.stl](./Designs/Motor%20Mount.stl)) and the back pulley([Pulley.stl](./Designs/Failed%20Ideas/Pulley(Used%20as%20bearing%20housing).stl)) from Visal vyasan's video.

However, I ran into an issue again. First, the back pulley actually did not fit my motor and in my haste I did not notice that the video I followed used a slightly different hoverboard motor, rendering the pulley useless. Second, the front shaft that was made with metal in the video, I had printed it in PLA+ which was much weaker and would not hold the weight of the motor like it was supposed to.

But, after some thought I came up with a great solution. A bearing cradle! I repurposed the two 608ZZ bearings from V1 and stuck them underneath the motor, creating a small square hole in the base and using small M8 Rod cutouts to hold them there. This worked perfectly and I didn't have to worry about the front shaft cracking from the weight of the motor. As for the pulley, I repurposed an 80 tooth pulley and extended its bore to around 18mm instead so it slid into the shaft. 

Though, since I had to make the pulley rotate with the bell of the motor and not the shaft, I had to find a... unique workaround. First, I took away the screws that came with the pulley to clamp on a rod. I cut off the head of two nails and stuck them inside those pre-made holes. The other end of that nail was buried inside a PVC Board that extended from both sides toward two motor screw holes and replaced the motor screw with a longer one so it clamped the PVC Board to the motor body as well. In this way, when the bell of the motor rotated, the nails would push to rotate the pulley as well even as the shaft stayed still. I then used the same belt, encoder, and pulley from my previous setup to get the readings for my wheel position.

Holding the back shaft still was another issue I came across since I wanted the front body to transfer the torque and the back shaft to remain still. I managed to hold the shaft using a RS775 motor mount I had, lifted up using two wood blocks nailed into the base. My first thoughts were to use simple PVC Board or even wood to stop the shaft from rotating with the motor(this failed horribly and was replaced as you will see later). I hooked the motor to my ODESC V4.2, powered by a 24 Volt 15 Amps SMPS, loaded the FFBeast firmware onto the board and voila! My first DD Wheel was ready for use.

<p align="center">
  <img width="366" height="304" alt="Sim Wheel V2" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Sim%20Wheel%20V2.jpeg"/>
</p>

I nailed an extra wall to the front and added a 6008DU bearing at the front to keep the motor in place and not spring out of the cradle during FFB spikes. But, this version, while it worked great and gave me the FFB I craved, had several issues:
<ol type="number">
  <li>The piece holding the shaft to the mount wore off really fast and killed the FFB mid-race.</li>
  <li>Due to some alignment issues the front shaft was not perfectly centered and so the front wall would move up and down as the motor rotated.</li>
  <li>The bearing was not properly secured.</li>
  <li>The raw firmware settings were holding the motor back.</li>
  <li>The wheel sat too close and my hands kept hitting either the wall or the base of the build.</li>
  <li>The board and SMPS were not clamped properly and slid around the base and jerked when FFB struck sometimes.</li>
  <li>The base was way bigger than it needed to be</li>
</ol>

So, I worked on it a bit more and managed to fix several issues and add some safety nets, leading me to V3:

<p align="center">
  <img width="225" height="400" alt="Sim Wheel V3" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Sim%20Wheel%20V3.jpeg"/>
</p>

This one was a good upgrade from the last. I swapped out the PVC/Wood shaft clamp for a solid metal one that bolted to my RS775 mount and held the shaft firmly tight, resulting into almost zero play. In my research I found back EMF can brick my PSU, or worse, destroy my board, and I was moving my motor a lot to test stuff back then. So, I added three 24 volt relays with 1N4007 diodes across their coil pins for flyback protection, for each of the phase wires. Meaning, when the PSU turned off the connection between the motor and controller would break and no amount of rotating the motor would send any voltage back to the controller or PSU. Now, granted, this is not a guaranteed solution as the relays could still arc when interrupting high motor current, say when the power goes out during a high speed corner. This really depends on the relays and controller's operating state itself, but so far I have tested these exact scenarios a few times and found no issues at all.

I also shortened the base and swapped out the front wall. Instead, I reused the pulley I 3d printed as a front bearing housing, holding the motor straight without crowding the space.

This version was already near perfect. But I still wanted a few more things, like:
<ol type="number">
  <li>A cooling system for my ODESC, the motor, and the entire setup after it's enclosed.</li>
  <li>Bring everything together and keep all the boards in the hub. So, my shifter and pedals connect directly to the side of my wheel base like in a commercial wheel.</li>
  <li>A nice proper enclosure.</li>
  <li>Paddle Shifters</li>
</ol>

So, I sat back to work on improving this further and developed it into V4, and eventually V5:

<p align="center">
  <img width="262" height="369" alt="Sim Wheel V4" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Sim%20Wheel%20V4.jpeg"/>
  <img width="303" height="256" alt="Sim Wheel V5" src="https://github.com/FBYT/DIY-Sim-Racing-Setup/blob/main/Pictures/Sim%20Wheel%20V5.jpeg"/>
</p>

Now, I know, this looks very cluttered. But I managed to finish what I wanted to achieve. I introduced a cooling system for my ODESC([ODESC4.2 Cooling designs.png](./Designs/ODESC4.2%20Cooling%20designs.png)), my motor, and the whole system. A top fan blow air directly onto the motor, the smaller fan from way before pushes air onto the heatsink of my ODESC, and a bottom fan pushes air out of the system. My fans were 12 Volt, so I had to use a buck convertor to transform my 24 Volt into a safe 12 Volts. 

Fun Fact, I actually blew my original buck convertor along with my 24 Volt 15 Amps SMPS due to ONE wrong connection(connecting the OUT terminals to the PSU instead). So, I had to spend extra money and found a 24 Volt 20 Amps SMPS instead, and opted to use the _XL4015 DC-DC Step-Down Buck Converter_ along with 1N5408 diodes on both its IN and OUT terminals to prevent the same mistake from ruining my parts again.

Lastly, I moved my Arduino Leonardo to the very back right above the buck convertor instead and added a _TM1638 Display Module_ using an Arduino Pro Micro I unnecessarily bought for something I don't remember, with SimHub to enhance the setup. Using a USB hub, I connected all three boards(ODESC V4.2, Arduino Leonardo, and Arduino Pro Micro) to a single USB cable, enclosed the setup and everything was done!

The FFB worked great. I had Pedals. I had an H-shifter. The tests went amazing(after some settings tweaking of course). Happy ending, right?

Well, not really. You see, I still wanted... paddle shifters. Now, I didn't mention this, but I did get the paddle shifters to work at one point, and you can even see them in the V5 image above. That time, I ran the wires directly from my limit switches to the board. The tangling was not really a problem cause I considered that and used a long thick cable. But after enclosing the setup, that technique didn't work anymore due to lack of space for the wire to flex. 

Thus, I sat down to work again, still working to find a solution to make the paddle shifters work. Now, the very thing that might come to mind is a coiled USB cable, but I feel like that's too simple and messy and I wanted kind of a clean, slip ring-ish soultion, if you know what I mean. 

But so far, this is it. But I will update this when I have a better version, hopefully, soon.

## Costs and Expenses:

# 📜 Licensing

This project uses a dual-licensing approach to cover both software and hardware/media assets:

* **Software & Code:** All code snippets, scripts, and firmware in this repository are licensed under the [MIT License](LICENSE).
* **Documentation, Images, & 3D Designs:** All photographs, build guides, and 3D printing files (STLs/STEP) are licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org).

### What this means for the DIY community:
* You are **free** to download, print, build, and modify this sim setup for your personal use.
* If you share your build online or remix my 3D designs, you **must give credit** back to this project.
* You **cannot sell** my 3D prints, build kits using my photos/guides, or commercialize this setup without my explicit permission.
