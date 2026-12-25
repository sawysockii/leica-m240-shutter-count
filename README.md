# Does the Leica M240 have the shutter counter?

Inspired by Alex Hude’s article, “[How to Hack an Expensive Camera and Not Get Killed by Your Wife](https://alexhude.github.io/2019/01/24/hacking-leica-m240.html)”.

## Intro

I was at university. I’d gone off to work with a student construction crew in a particularly beautiful part of the country, and quite a few of us had brought cameras along. When I wasn’t working I was taking pictures. I had my first SLR, a Nikon D70. One of the guys had brought a film Leica R.

That was how I found out about Leica. I also learnt that there were these rangefinders, the Leica Ms, whose owners apparently constituted a separate caste even among Leica owners. On my student budget, an M was completely out of reach. And that was before you priced a lens.

Time passed. I grew up. I went through various Nikons, a Canon EOS-1D Mark II, a 1Ds Mark II, some Fujis. And then, at the ripe old age of forty, I suddenly felt I was ready, both financially and emotionally, to buy my first Leica M. I wanted a digital rangefinder. Apparently I’d remembered more of those conversations at university than I thought.

<p align="center">
  <br>
  <img src="figures/leica-m240.jpg" width="75%" alt="My black Leica M (Typ 240) with a Summicron-M 35 mm f/2 ASPH.">
</p>
<p align="center">
  <sub><strong>Fig. 1</strong>&nbsp; · &nbsp;This is what my Leica looked like the day I bought it. It looks exactly the same today.</sub>
  <br><br>
</p>

I found a black M (Typ 240) second-hand. It looked very good for its age and came with an almost embarrassing number of accessories. Two leather cases, a viewfinder magnifier, two original batteries, several straps, one of them real silk, and the [Leica Multifunctional Handgrip M (No. 14495)](https://leica-camera.com/en-US/photography/accessories/grips/multifunctional-handgrip-m).

According to the warranty card, the first owner bought the camera on **7 March 2014**. I bought it on **25 November 2023**. The best part of ten years had elapsed, and I was curious about the same thing anybody buying a used camera is curious about. How many pictures had this one actually taken?

There was some wear on the body. Somebody had apparently had a go at cleaning the sensor, too. At f/22 I could see a few little spots (scratches) at the bottom of the frame. I checked everything I could check, but I knew going in that the M240 wouldn’t tell me its shutter count.

So I bought it. In my first month with the Leica I took more than 3,000 photographs.

## A button combination

Some time after I bought the camera I came across [Alex Hude’s article](https://alexhude.github.io/2019/01/24/hacking-leica-m240.html), published on 24 January 2019. If you own a Leica you’ve quite possibly read it.

Alex was interested in some fairly fundamental questions. What hardware had Leica used? How did the various bits talk to one another? How did the camera decide what to do and when?

My question was rather more down to earth. What was the shutter count on my Leica the day I bought it?

I was enormously impressed by what Alex could do. He’d taken the firmware apart, found the debug menu, worked out the connections under the baseplate and used the Multifunctional Handgrip M to get a memory dump out of his camera.

And then I thought, “Hang on a minute. I’ve got that handgrip too!” Perhaps I could do something along the same lines…

There was one small omission. Having gone to all the trouble of finding the button combination, Alex had quite deliberately left it out of the article.

I poked about in his code for a bit. It soon became apparent that there was a slight gulf between Alex’s programming skills and mine. It was going to take me a very long time just to understand what he’d done. I left it at that.

Somewhere along the way I sold the handgrip. I never used the thing anyway. It did make the camera a little more comfortable to hold, I’ll give it that. It also made it heavier and, to my eye, spectacularly ugly. I bought a thumb rest. That settled the matter as far as ergonomics were concerned.

I’d started working with AI in earnest around the middle of 2025.

On **21 October 2026**, it occurred to me that I could just put Alex’s article into AI and ask it to take apart the firmware on my camera.

AI downloaded the firmware, followed Alex’s account and came back with the button combination.

I went straight for the camera.

## So what did I get out of it? Almost nothing, to be honest.

At any rate, there wasn’t the slightest hint of a shutter count in there ((

I did get rather excited about an additional RAW format. It turned out to contain a great deal of extra service information. Extra dynamic range over the ordinary DNG? Nope...

There was even a setting called *Adaptive Dynamic Range*. I shot JPEGs with and without it. Nope... No difference. AI traced the setting through the menu code but couldn’t find anything in the JPEG processing that used it. As far as my photographs were concerned, the switch might just as well have been painted on.

I also found the combinations for the other Ms. If you're interested: there you go!

### The combinations

On the **M240**, open **Reset** and stop at **Reset camera settings?** Don’t confirm the reset. On the **M10 and M11**, go to **Main Menu → Camera Information → Regulatory Information**.

Hold down the button in the third column while you tap the first sequence. **Let go of it.** Hold it down again, tap the second sequence, then let go again. On the M10 and M11, PLAY needs to register as a long press each time. The arrows are individual short presses. SET means the centre button.

| Camera and firmware | Menu | Hold | First sequence | Second sequence |
|---|---|---|---|---|
| M240/246 | DEBUG | DEL | ↑ → ↓ ← ↑ | ↑ ← ↓ → ↑ |
| M10/10R | DEBUG | PLAY | ↑ → ↓ ← ↑ | ↑ ← ↓ → ↑ |
| M10/10R | DEBUG Service Menu | PLAY | ↑ ↓ ← → | → ← ↓ ↑ |
| M11 | DEBUG | PLAY | ↑ → ↓ ← ↑ | ↑ ← ↓ → ↑ |
| M11 | DEBUG Service Menu | PLAY | ↑ ↓ ← → | → ← ↓ ↑ |
| M11 | DEBUG Radio/USB Test | PLAY | SET × 3 | SET × 3 |

All combinations are tested on real cameras and working.

## So is there a counter or isn’t there?

Yes and no. Let’s take it one thing at a time.

Which bit of the Leica would know how many times the shutter had fired?

The main processor, Maestro, looks after the menus, files and much of the business of running the camera. A Renesas SH7216 controller deals with the hardware, including the shutter, and has some non-volatile memory of its own. There’s also a DSP, a processor particularly good at doing arithmetic on image data, and an FPGA. With the latter you can configure the logic itself to do several things at once as data comes off the sensor.

I spent the next few weeks nagging AI to go through the firmware block by block. Every function, every call, every flag.

In the course of all this, AI put together [a complete interactive atlas of the functions in the M240 firmware](atlas.html). You can have a look and see for yourself.

<p align="center">
  <br>
  <img src="figures/01-firmware-EN.png" width="75%" alt="Call graphs of the Maestro processor and the Renesas controller.">
</p>
<p align="center">
  <sub><strong>Fig. 2</strong>&nbsp; · &nbsp;The two call graphs AI drew for my M240. The main processor is on the left and the camera controller on the right.<br>Each dot is a function. A line means one function calls another. The links below take you to the interactive versions.</sub>
  <br><br>
</p>

[Explore the main processor](atlas.html#fr) · [Explore the controller](atlas.html#sh) · [Go straight to the shutter journal](atlas.html#rk)

Pick a group and a subgroup, then hover over a function or a line. A line running off the screen leads to another part of the map. If you’re reading this in the GitHub repository, download the [atlas file](atlas.html) and open it in a browser. On the published site the links open the interactive maps directly.

AI found two counters. I’ll call them **R** for *release* and **K** for *cocking*. Those are my names for them. What exactly constitutes “cocking” as far as the controller is concerned is another question. I took it to mean getting the shutter ready for the next exposure.

The camera saves both numbers in a journal in the controller’s memory. And one of them, R, was sitting in the manufacturer’s notes in every DNG I’d been taking all this time.

Here’s what AI read from three consecutive DNGs I’d taken on 21 October.

| File | R |
|---|---:|
| L1004238.DNG | 164 |
| L1004239.DNG | 165 |
| L1004240.DNG | 166 |

Lovely. Except that by then I’d already taken well over 20,000 photographs with the thing myself.

If you’d like to see what R says in your own DNGs or out-of-camera JPGs, there’s [a separate Jupyter notebook](notebooks/04_READ_R_FROM_DNG_AND_JPEG.ipynb) for that. Put a few files in the same folder as the notebook and run its one and only code cell. You’ll get a table like the one above.

I went back through my archive. AI read 280 in the first picture I could find from the day I bought the camera. One from June 2024 gave me a figure of over 537 million. Six file numbers later it was zero. Two more and it was two.

I changed the battery. The frames either side read 171 and 172. I opened the shutter to blow some dust off the sensor. The photographs before and after read 178 and 179. The shutter had physically opened and closed an extra time. R hadn’t counted it.

Things were getting tricky very quickly\)\)

Perhaps I ought to get a dump after all.

For that I needed the handgrip.

## An hour in a camera shop

That was the first time I regretted selling my handgrip.

Fortunately I was on holiday in a big city, with time to spare for this sort of nonsense. I went online and found a used handgrip in a camera shop right in the centre of the city. Bingo!

I asked AI to write the software, with Alex’s article as a guide, and to spell out exactly what I was supposed to do, step by step. I took two laptops, an old one and a new one, just in case the handgrip got on better with a computer of its own vintage.

I asked the chap behind the counter if I could try the grip and explained that I wanted to connect it to a computer and run a few tests. He was perfectly happy with that!

On **30 October** I spent a full hour in that shop, on their Wi-Fi, running cells in a [Jupyter notebook](notebooks/01_M240_SHOP.ipynb), getting errors, discussing them with AI, changing the code and trying again. In practice I kept having to turn the camera off and on and start a fresh session between operations.

In the end it worked exactly as Alex had described. The computer sent a request over USB. The Leica copied its main flash memory onto its own SD card. There it was: `ROM_DUMP.bin`, **67,108,864 bytes**.

<p align="center">
  <br>
  <img src="figures/03a-handgrip-EN.png" width="75%" alt="The laptop sends the request through the handgrip. The camera writes the main flash image to its SD card.">
</p>
<p align="center">
  <sub><strong>Fig. 3</strong>&nbsp; · &nbsp;I sent the request through the handgrip. To get the file, I had to take the SD card out of the Leica.</sub>
  <br><br>
</p>

I thanked the man, handed back the grip and offered him the button combinations by way of payment for his hospitality. He was absolutely delighted. He’d been taking cameras to some service engineer to have their shutter counts checked. I took that engineer's phone number, too.

I went home feeling quite pleased with myself. AI went through the dump and the firmware.

And what do you suppose it found?

No lifetime shutter count in there either.

There was a counter for the main processor’s settings, though. [This little notebook](notebooks/02_ANALYZE_ROM.ipynb) gave me **1,206**. Alas, this one was no use to me either. It’s not cumulative and can be reset.

## One frame forward, 66 back

I was rather busy towards the end of October. On 1 November I got back to my experiments with AI. I started feeding it my DNGs a few at a time to see what R did from one photograph to the next.

<p align="center">
  <br>
  <img src="figures/02-dng-EN.png" width="75%" alt="Plot of DNG files 4508 to 4525, showing jumps of minus 66, plus 58 and minus 59 in R.">
</p>
<p align="center">
  <sub><strong>Fig. 4</strong>&nbsp; · &nbsp;The three jumps in R that AI found in my DNGs. Just twenty seconds separate frames 4510 and 4511.</sub>
  <br><br>
</p>

I mentioned earlier that R jumps about. Here we caught it in the act three times in a single sequence. And this time I had the photographs on either side of all three jumps.

Look at frame 4510. R is 468. On the next frame it’s 402. It counts up quite happily to 411, then jumps to 469. Why 469? Well, that’s exactly one more than the 468 it had left behind. It gets to 471 and drops to 412. Which happens to be exactly one more than 411.

Most of the time the camera’s own routines do a very good job of keeping that graph almost straight. One more photograph, one more on the counter. It’s the occasional step of 66 in the wrong direction that rather spoils it.

## The wrong memory

By the time I was back home, AI had a suggestion for me. I’m paraphrasing:

“Now I need you to read the controller’s DataFlash over UART.”

This was the second time I regretted selling the handgrip.

The journal I wanted lived inside the Renesas controller. I’d brought home 64 MiB from an entirely different chip.

UART is a serial interface. In my case that meant a wire to transmit, a wire to receive and a common ground. The contacts were there on the very same connector under the baseplate. What I’d failed to establish, while I had the grip in my hands, was whether it offered the computer a separate way to listen to those lines. I still don’t know.

AI is very like a human assistant in this respect. It forgets things, makes a mess of things and occasionally remembers to tell you something rather important after you’ve travelled to another city and given the equipment back.

I rang the former Leica service engineer whose number I’d got at the shop. He told me that to check the shutter count on an M240 he needed a connection to a remote Leica server. He no longer had that connection. He didn’t tell me how it worked. I was by then fairly convinced the serial port had something to do with it, but that part was my deduction.

Back to Alex. He’d worked out which pins to use. In [the UART section of his article](https://alexhude.github.io/2019/01/24/hacking-leica-m240.html#uarts) he describes seeing the bootloader banner, typing `help` and getting his characters echoed back. The [list of commands](https://alexhude.github.io/2019/01/24/hacking-leica-m240.html#ptp-again) Alex got from `help` further down the page came over USB, via PTP. By then he was talking to Maestro.
He’d even spotted a reference to the DataFlash driver. Here’s what he says about the SH7216 firmware:

> “I have […] recognised all functions, but didn’t really dig into it much since I was lot more curious about the main processor firmware.”
>
> — Alex Hude, [System Control](https://alexhude.github.io/2019/01/24/hacking-leica-m240.html#:~:text=I%20have%20obviously%20put%20it%20into%20IDA)

The dump Alex describes is the one I’d come home from the shop with. He never says he tried to get the other one.

## An apology to anybody who can solder

Much to my astonishment, I found the mating connector on AliExpress. A Samtec ERM8-013-05.0-L-DV-K-TR, if you’re wondering. I ordered that, a CP2102 USB-to-UART board, some Dupont leads and a packet of 4.7 kΩ resistors. The whole lot, including delivery, came to no more than $25.

I spent quite a while thinking about how to attach the wires to that tiny connector. The best I could come up with was some very fine copper wire.

At this point I’d like to apologise to anybody who works seriously with microelectronics. If you think what you’re about to see is barbaric, I entirely agree. I didn’t have a soldering station, I can’t solder, and by now I was dying to know what was in there.

<p align="center">
  <br>
  <img src="figures/00-adapter.jpg" width="75%" alt="My M240 with the baseplate off, connected to a laptop through three wires and a CP2102 board.">
</p>
<p align="center">
  <sub><strong>Fig. 5</strong>&nbsp; · &nbsp;My homemade UART "adapter"</sub>
  <br><br>
</p>

Owing to the, shall I say, rather variable quality of the manufacturing, getting all three contacts to stay put at the same time took some doing. AI wrote [another notebook](notebooks/M240_DataFlash_Auto.ipynb). I was the one holding the wires.

If I started listening with the camera already on, I got silence. If I started listening *before* I switched it on, I could see the startup messages.

My notebook waited until the bootloader had handed over to the controller’s main program. Then it sent `help` followed by a carriage return and a line feed (`CR LF`), the equivalent of pressing Enter. The camera can echo each letter as you type it. It needs the end of the line to know you’ve finished. Alex’s picture stops at the `h`, so I can’t tell you what his terminal sent after the `p`.

I got the echo too. Then, on the very next line, `help → Print the help text`. Another 37 commands followed. I particularly liked the explanation of the last one:

`adjust → Execute the adjust commands`

Getting the memory itself took a separate request. The bit the help text left out was `0x4203`. AI had found it in the SH7216 firmware. It tells `adjust` to read the DataFlash. The notebook sent `adjust 0x00004203 0x0000 0x0000`, then a single capital `C`. That was the laptop telling the camera it was ready to receive a file using XMODEM. The controller sent it in 32 packets of 1,024 bytes, each with its own error check. The laptop checked and acknowledged each packet as it arrived.

<p align="center">
  <br>
  <img src="figures/M240-03-USB-UART-EN.png" width="75%" alt="Two routes through the baseplate connector, one to main flash by USB and one to controller memory by UART.">
</p>
<p align="center">
  <sub><strong>Fig. 6</strong>&nbsp; · &nbsp;The same socket under the baseplate, fifty days apart. At the top is the file I got in the shop. At the bottom is the one I got at home.</sub>
  <br><br>
</p>

I finally got my dump. Three of them, in fact, just to be on the safe side. As it turned out, that was a wise decision.

<p align="center">
  <br>
  <img src="figures/M240-UART-dump-files.png" width="25%" alt="Files from three UART reads of my Leica M240, with DataFlash dumps and JSON reports at 22:11:49, 22:15:48 and 22:19:03.">
</p>
<p align="center">
  <sub><strong>Fig. 7</strong>&nbsp; · &nbsp;The three files I was after end in <code>_DataFlash.bin</code>. <code>TX</code> is what my laptop sent, <code>RX</code> what the Leica sent back. The notebook wrote a JSON report for each read.</sub>
  <br><br>
</p>

There was just one thing. **All three dumps were different.**

## What was in those 32 kilobytes?

When AI compared the three files byte by byte, 4,957 of the 32,768 positions differed in at least one read. What interested me was where. AI marked the areas the firmware actually uses.

<p align="center">
  <br>
  <img src="figures/Leica-M240-DataFlash-Full-Map-EN.png" width="75%" alt="Four maps of controller memory, with differences outside the calibration, settings and accepted records.">
</p>
<p align="center">
  <sub><strong>Fig. 8</strong>&nbsp; · &nbsp;Three reads of my camera’s memory, laid one over the other. Orange marks the bytes that differed. Everything in green matched in all three files.</sub>
  <br><br>
</p>

There’s a peculiarity of this particular chip. [Renesas explains it in sections 2.1.1 and 2.1.2 of the DataFlash application note](https://www.renesas.com/en/document/apn/sh7216-group-data-flash-reprogramming-using-background-operation-bgo). Read an erased location in the usual way and the value you get back is undefined. There’s a separate way to check whether it’s blank. The Leica checks a whole block, so if there’s something at the beginning, the dump includes the rest of the block as well.

The first block contained factory calibration data. The second held diagnostic settings. The last two were the ones I’d spent two months trying to get at.

One was the R/K journal. **No dates.**

The other was an error log. **Dates and times.**

### R/K journal

The shutter journal has room for 512 records of 16 bytes each. Four bytes for R, four for K, six more bytes, a checksum and a sequence number. For counting photographs I’m interested only in R.

Say I switch on the camera, take ten pictures and switch it off. If the camera saves the counters at shutdown, it can put the new values into *one* slot. It doesn’t have to put ten entries into the journal. If I just look at pictures there may be nothing new to save. There are other ways of triggering a save too.

That distinction matters. **512 slots is the capacity of the journal, not the shutter count at which it fills up.**

<p align="center">
  <br>
  <img src="figures/04-dataflash-EN.png" width="75%" alt="The shutter journal has 512 slots. The first 151 form a valid sequence.">
</p>
<p align="center">
  <sub><strong>Fig. 9</strong>&nbsp; · &nbsp;My shutter journal, one square per slot. The Leica accepted the 151 entries in green and stopped at the square outlined in white.</sub>
  <br><br>
</p>

When the camera starts up it reads from the beginning. It checks that each sequence byte is the one it expects and adds up the first fourteen bytes of the record. It keeps the last two hexadecimal digits of the sum and compares them with the stored checksum. At the first failure it stops.

Of the 361 slots beyond the accepted sequence, 261 still had exactly the expected sequence byte in all three dumps. Three isolated records even passed both checks each time: slot 166 with R = 794, slot 217 with 1,073 and slot 422 with 2,876. They look very much like traces of earlier use. Between the first two AI found a rise of 279 in R over 51 slots. That would give 5.47 per save, provided the two entries belonged to the same run. There’s no date on either of them.

AI put [the journal reader and the arithmetic](notebooks/03_DATAFLASH_ANALYSIS.ipynb) in a separate notebook. Give it a dump of your own and you can see where your camera stopped reading.

Here’s what AI got when it plotted R for the 151 records the camera *did* accept.

<p align="center">
  <br>
  <img src="figures/M240-05-R-EN.png" width="75%" alt="R rises from 3 to 631, dropping from 472 to 412 between two consecutive accepted records.">
</p>
<p align="center">
  <sub><strong>Fig. 10</strong>&nbsp; · &nbsp;R went from 3 to 631 in 150 steps. AI calculated a mean net increase of 4.19 per save, including the dip between slots 101 and 102.</sub>
  <br><br>
</p>

And what, you may well ask, can I tell from that graph?

Very little, to be perfectly honest.

Fit a straight line to those points, multiply its slope by 512 and I’d have a rough idea of how many pictures I take in the course of filling a journal. For one thing, that would give me *my* shutter count, which I know exactly. For another, I could write a whole article on the pitfalls of doing it that way, starting with which slope to use. I haven’t the slightest desire to write it.

I started at **L1000502** on 25 November 2023 and got to **L1004741** on 19 December 2026. I went through 9999 twice, on 12 June 2024 and again overnight on 24–25 January 2026. Counting both end frames, that’s **2 × 9,999 + 4,741 − 502 + 1 = 24,238 photographs**.

By the end of June 2024 I’d already taken **10,848** of them. Even the steepest line AI fitted came up **17.6% short** over the six complete intervals I could check against my photographs.

I can’t imagine that my shutter count is of the slightest interest to anybody else. Come to think of it, it wasn’t the one I’d gone to all this trouble to find out either.

### Error log

Now, this was rather more interesting.

I’d spent the best part of two months trying to get at the shutter counters. And all the time, sitting right next door to them, in the last eight kilobytes of memory, was **the only dated history of the first owner’s use of the camera that the Leica had kept**.

I did have two other numbers, of course. My first DNG in the shop gave me R = 280 and file number 0502. Presumably he’d left off at 0501. Had he taken his last hundred photographs the week before I bought the Leica, or five years earlier? You try getting that out of 280 and 501.

There’s room in the error log for 1,024 entries of eight bytes each. Two bytes for the error code, four for the date and time, one for the checksum and one for the sequence number. AI decoded 58 entries. I threw out the 26 dated before the first sale. That looked to me very much like somebody at the factory trying the thing out.

Here are all the others. **Eighteen of his and fourteen of mine.**

<p align="center">
  <br>
  <img src="figures/M240-12-error-log-EN.png" width="75%" alt="All 32 error log entries since the first sale. The run of five 8001s in October 2016 is a possible firmware update. The three B004s on 8 January 2019 are the first owner’s last entries.">
</p>
<p align="center">
  <sub><strong>Fig. 11</strong>&nbsp; · &nbsp;His eighteen and my fourteen. AI plotted every entry since the first sale. The question mark against the update and the shaded period are my guesses.</sub>
  <br><br>
</p>

[Read the 32 entries in the order the camera wrote them](data/error-log.csv) · [Read both journals from a dump](notebooks/03_DATAFLASH_ANALYSIS.ipynb)

What did those eight codes mean? AI traced all eight codes back to the places in the controller firmware that record them.

| Code | His | Mine | How I read the entries |
|---|---:|---:|---|
| **A00E** | 2 | 0 | One of the input channels gave a reading of zero. |
| **8000** | 2 | 2 | The image processor still hadn’t acknowledged a message after several attempts. |
| **8001** | 7 | 1 | A command was refused or unavailable in the camera’s current state. |
| **B001** | 0 | 1 | The shutter controller entered its error routine. |
| **B002** | 0 | 1 | An expected signal failed to arrive during a shutter operation. |
| **B004** | 3 | 0 | The shutter mechanism failed a position check. |
| **B006** | 2 | 2 | The controller found an error flag set while handling the shutter. |
| **A00A** | 2 | 7 | I assume the Leica was starting a new R/K journal. |
| **Total** | **18** | **14** | |

On 25 March 2025 at 17:29 my Leica managed a B001 and a B002 in the same minute. If you’re inclined to count the occasions on which something went wrong, it’s worth bearing that in mind.

### What was so special about A00A?

I’d expected to be interested in the codes beginning with B. After all, it was the shutter I’d been asking about. The one that finally got me somewhere was **A00A**. It came up more often than any other code, and it was the only one of the eight I could trace back to the journal I’d just plotted.

AI found five ways of getting an A00A in the [part of the firmware that saves R and K](atlas.html#rk).

1. **The first write fails.** The controller treats the block as blank but can’t write the first pair of R and K readings.
2. **The camera can’t erase a full journal.** The camera has used all 512 slots. It tries to clear the block and fails.
3. **The Leica erases the full journal successfully.** This is my favourite. The controller then tries to write the first pair of R and K readings to `0x10`. The journal starts at `0x80104000`. The driver quite rightly refuses the write, and the controller logs **A00A**. R and K are still in working memory. If the Leica finds no valid first entry at the next switch-on, it sets both to zero.
4. **The check fails.** The controller can’t establish whether the block is blank.
5. **A later write fails.** There’s still room in the journal, but the camera can’t add another pair of readings.

Now suppose the Leica has used all 512 slots. The next time it tries to save R and K, it has to erase the old journal. If the erase fails, the Leica logs A00A, as you’d expect.

**With firmware 2.0.3.0, the Leica logs A00A even when it erases the full journal successfully.** It’s the very first write to the new journal that fails.

And the first case? The Leica goes back to the first slot each time it starts a new R/K journal. Those three entries AI could still read further down in mine look very much like traces of an earlier one.

More than five months went by between the date on the warranty card and the first A00A. I rather doubt the first owner waited that long to take his first photograph.

My own seven A00As came a few thousand photographs apart. Even the closest two had **2,536 photographs** between them. A journal filling up again and again would explain that spacing. The last two faults could occur almost anywhere in the journal.

My whole calculation rests on the assumption that **each A00A marks the start of a new R/K journal** and that the Leica recorded one every time it replaced a full journal.

## And what do I know about the first owner?

Remember the date I mentioned [right at the beginning](#intro)? **7 March 2014**, the date on the first owner’s warranty card. That’s where I start counting.

His first two entries were a pair of A00Es on 24 March. Then an 8001 on 15 August. Two days later, on **17 August at 21:49**, his first A00A.

I had to go all the way down to **26 August 2017, 17:58** for the next A00A.

If I’m right about A00A, he filled his first journal in about **164 days**. The second took **1,105 days**. He then kept the camera for another **2,282 days** without filling a third. I finished it for him.

There was something rather curious about the five entries immediately above his second A00A.

### Five 8001s in a row

| Date on the camera | Time | Code |
|---|---|---|
| 23 Oct 2016 | 20:06 | 8001 |
| 23 Oct 2016 | 20:07 | 8001 |
| 23 Oct 2016 | 20:09 | 8001 |
| 23 Oct 2016 | 20:10 | 8001 |
| 24 Oct 2016 | 07:30 | 8001 |

The log showed precisely one 8001 during my ownership. I looked at the date. **30 October 2026**.

Remember the camera shop? The handgrip, the two laptops and the hour I spent asking the Leica to do things it was singularly reluctant to do?

I wondered whether he too had been trying to get the camera to do something slightly out of the ordinary. **Could he have been updating the firmware?**

I’d been so interested in the 280 in my first photograph that I’d overlooked a rather more obvious question. Which firmware had the Leica been running when I bought it?

AI checked the `Software` field in `L1000502.DNG`. **2.0.3.0**. The very version AI took apart in October 2026.

The first owner bought the camera on **7 March 2014**. Leica [released that version on **29 April 2016**](https://leica-camera.com/sites/default/files/downloads/132650/Press%20information_Firmware%20Update%20M.pdf). By the time I took my first photograph on **25 November 2023 at 12:29:09**, it was already on the camera. It’s a fair bet, then, that it was the first owner who installed 2.0.3.0.

The first of those five 8001s came on the evening of Sunday **23 October 2016**, exactly **177 days** after the release. If that’s when he updated the camera, he’d waited the best part of six months. Just what I’d expect of a cautious owner.

Why on earth should I care *when* he’d updated it?

Because of the **0502**.

[Two owners discussing that very version](https://www.summilux.net/forums/viewtopic.php?f=10&t=77348&start=15) had their file numbering reset. One of them explained how to get the old number back. Put a card in with your last photograph on it and take another one. AI found both parts of the story in the code. If the new firmware can’t use the old settings, the numbering can start afresh at 0001. A higher number on the card can pick up the old sequence again.

That’s why there’s a question mark on the graph against **23 October 2016**. An update followed by a fresh start at 0001 would give me somewhere to start counting. The log records neither event.

There’s a rather important distinction here. Maestro looks after the file number. The shutter journal lives on the other chip. Even if the file number went back to 0001, he’d still be partway through the same journal.

### Another assumption

AI matched the dates of my seven A00As to the photographs in my archive. Between the first and the last, the file number went from 3716 to 4092, twice round the clock.

| My seven A00As | First three intervals | Last three intervals | Change |
|---|---:|---:|---:|
| Days | 412 | 606 | +47% |
| Photographs | 10,603 | 9,771 | −7.8% |
| Estimated switch-ons¹ | 1,536 | 1,536 | 0% |
| Photographs per day | 25.72 | 16.13 | −37.3% |
| Switch-ons per day | 3.73 | 2.54 | −31.9% |
| **Photographs per switch-on** | **6.90** | **6.36** | **−7.8%** |

¹ One save stands in for one switch-on with photographs. The archive gives **2 × 9,999 + 4,092 − 3,716 = 20,374 frames**. The seven A00As give six intervals. At 512 saves each, that works out at **6.63 frames per switch-on** over the six intervals. [File numbers at the seven boundaries](data/file-boundaries.csv)

It’s the last line that interests me. I was switching the Leica on less often, but once I’d switched it on I took much the same number of pictures. **I suspect that, for any one photographer, the average number of pictures per switch-on stays remarkably constant** (apart from the odd exception you always get in real life).

I wondered whether the first owner’s figures would make sense on that basis. AI worked backwards from his eighteen entries and my first file number.

- **The two A00As.** An empty journal at the first sale and 512 saves per completed journal. The first owner’s average number of photographs per switch-on stays constant over those two journals. He gets his own average.
- **The five 8001s.** Assume a firmware update and a fresh start at 0001 on 23 October 2016 at 20:06. Allow one file number per photograph, no restoration of the old sequence from a card and, for the first calculation, no trip through 9999.
- **The handover.** Take 0501 as his last file number. Use R = 280 in my first DNG as the approximate number of photographs since his second A00A. Using my first reading for his last introduces a possible one-frame difference even if R behaved itself.
- **Days with errors.** Count each day with an entry once, however many entries the camera made. Starting on 7 March 2014, AI found **4, 3, 3, 1 and 1** such days in five successive 365-day periods. Use their decline as a rough guide to the longer-term change in shooting frequency. Allow for an initial burst of enthusiasm like my own.

### When did he put the Leica away?

There’s one more date I need. Have another look at the top half of the graph, particularly the space between the three B004s and the day I bought the Leica.

<p align="center">
  <br>
  <img src="figures/M240-error-log-timeline.png" width="75%" alt="The last B004 was on 8 January 2019. The log is silent for 1,782 days before the sale on 25 November 2023. The shaded period starts 172 days into that gap.">
</p>
<p align="center">
  <sub><strong>Fig. 12</strong>&nbsp; · &nbsp;The Leica supplied 8 January 2019. I supplied 29 June. The shaded area is the time I think the camera spent on a shelf.</sub>
  <br><br>
</p>

**1,782 days without a single entry.**

I’d be the last person to suggest that a Leica has to complain every time you use it. Mine let me take **3,215 photographs in 37 days** before it made a single entry on my behalf.

All the same, it had taken him 164 days to fill his first journal and 1,105 to fill his second. In the next **2,282 days** he hadn’t finished the third. On my reading of that first DNG, he’d taken about **280 photographs in six years and three months**. I suspect he’d stopped using the camera well before I came along.

I was reluctant to make 8 January 2019 his last day out with the Leica. How much longer should I give him?

AI checked my part of the log. The longest I’d gone without a single error while using the Leica regularly was **172 days**, from **23 July 2025** to **11 January 2026**. (At that sort of interval you’d get about two errors a year, which sounds perfectly reasonable to me.)

Why use my 172 days when he’d already managed 500? My photographs tell me I’d been using the Leica throughout those 172 days. I had no such record for his 500.

I gave him those 172 days after the last B004. That took him to **29 June 2019**, or **500 + 172 = 672 days** after his second A00A. That’s where I stopped counting photographs for him.

That leaves **1,782 − 172 = 1,610 days** on the shelf. Just under four and a half years. I’ll show you how much difference it makes if I move that date.

## Modelling the user scenario

On that reading, his first A00A marks the start of the second R/K journal and his second A00A the start of the third. The proposed restart falls inside the second journal. With no rollover, the 501 numbers before 0502 span the end of that journal and the beginning of the next.

| Constraint | Photographs |
|---|---:|
| From the assumed restart to my first file, excluding my 0502 | 501 |
| From the second A00A to the sale, using the handover reading | 280 |
| **From the restart to the second A00A** | **501 − 280 = 221** |

AI fitted a shooting rate with two components, a short initial burst and a slower decline. The fit has to put **221 photographs** in the last 307 days of the second journal and **280** in the next 672 days. The first two complete journals must contain the same number of photographs.

The fit gives **2,880 photographs** in the first 798 days of the second journal. Adding the last 221 gives **3,101** for that journal and, by the constant-average assumption, **3,101** for the first.

<p align="center">
  <br>
  <img src="figures/M240-14-first-owner-EN.png" width="75%" alt="Estimated cumulative photographs for the first owner. The two A00As mark the assumed starts of the second and third R/K journals. The estimate is 3,101 frames in each of the first two journals and 280 in the third.">
</p>
<p align="center">
  <sub><strong>Fig. 13</strong>&nbsp; · &nbsp;AI fitted the curve to the two A00As and the assumed numbering reset. The dashed line is the period of inactivity assumed in the model.</sub>
  <br><br>
</p>

| Date | Event | File number¹ | Frames added | Running total |
|---|---|---:|---:|---:|
| 7 Mar 2014 | First sale | — | — | 0 |
| 17 Aug 2014 | First A00A | — | 3,101 | 3,101 |
| 23 Oct 2016 | Assumed update and reset | Next 0001 | 2,880 | 5,981 |
| 26 Aug 2017 | Second A00A | 0221 | 221 | 6,202 |
| 8 Jan 2019 | Last B004 | ≈0446 | 225 | 6,427 |
| 29 Jun 2019 | Assumed end of use | 0501 | 55 | **6,482** |
| 25 Nov 2023 | Handover | My first 0502 | 0 before sale | **6,482** |

¹ The file numbers before my 0502 are reconstructed. The log supplies the A00A and B004 dates. The estimates are rounded to whole photographs.

| First owner | First journal | Second journal |
|---|---:|---:|
| Days | 164 | 1,105 |
| Estimated switch-ons per day | 3.12 | 0.46 |
| Estimated frames per switch-on | **6.06** | **6.06** |

My **6.90** and **6.36** came from matching the log to my photographs. I had no photographs of his. I’d assumed his average stayed the same across the two journals. The figure itself, **3,101 ÷ 512 = 6.06**, came out of the calculation.

**3,101 + 3,101 + 280 = 6,482 photographs before I bought it.**

**6,482 + 24,238 = 30,720 photographs by 19 December 2026.**

Suppose I’ve got the date he put the Leica away wrong. AI varied that date alone. For the last column I subtracted the final 280 photographs from his total and divided by **2 × 512**.

| Days after the last B004 | First owner | Both owners | His frames per switch-on |
|---|---:|---:|---:|
| 120 | 5,074 | 29,312 | 4.68 |
| **172** | **6,482** | **30,720** | **6.06** |
| 210 | 7,205 | 31,443 | 6.76 |

<details>
<summary>For anybody who would actually like to do the sums</summary>

AI started the clock on 7 March 2014. Let *t* be elapsed days divided by 365. Fitting a Poisson curve to 4, 3, 3, 1 and 1 days with errors gives an annual multiplier *q* of 0.704153. There’s a great deal of uncertainty in that figure. The 95% interval for the multiplier runs from about 0.43 to 1.09 and includes no change at all. In my own three years the counts were 5, 3 and 5, even though I plainly slowed down.

AI used **qᵗ × (b + a × exp(−k t))** for the number of frames per year while the camera was in use. The first term inside the brackets is the ordinary rate. The second lets the initial enthusiasm wear off rather quickly. AI integrated the rate between dates. The first two areas, from sale to A00A #1 and from A00A #1 to #2, must be equal. The area from 23 October 2016 at 20:06 to A00A #2 must be 221, and the area from there to 29 June 2019 must be 280. AI obtained b ≈ 685.32, a ≈ 9,408.43 and k ≈ 1.59676. Beyond that date the model sets the rate to zero.

[Run the calculation](notebooks/03_DATAFLASH_ANALYSIS.ipynb) · [The dated log](data/error-log.csv) · [File numbers at each A00A](data/file-boundaries.csv)

</details>

### One trip through 9999

“Just a minute,” a particularly inquisitive reader might say. “Couldn’t he have taken twenty or thirty thousand photographs and still left you with 0502?”

Quite. The Leica goes straight from 9999 to 0001, so each trip round the clock adds 9,999 photographs. If he started again at 0001 on **23 October 2016**, my 0502 could have followed **501, 10,500, 20,499 or 30,498** photographs.

Let’s try one trip through 9999. Of his two A00As, only the second fell after the assumed reset. That was on **26 August 2017**.

| After the assumed reset | No rollover | One rollover |
|---|---:|---:|
| File numbers before my 0502 | 501 | 10,500 |
| Frames after the second A00A | 280 | 280 |
| **Frames between the reset and the second A00A** | **221** | **10,220** |

Can I still get him anywhere near six photographs per switch-on? At **6.06**, he’d need **about 1,690 switch-ons** for those 10,220 photographs.

He had part of a 512-entry journal left. Give him the whole lot and the lowest I can get is **10,220 ÷ 512 = 19.96 photographs per switch-on**. Without a rollover, all three estimates above fall between **4.68 and 6.76**.

He could have changed his habits, of course. But if my average suddenly went from six pictures per switch-on to twenty, I’d sooner suspect somebody else had been using my Leica. That’s why I’ve settled on **6,482 photographs**.

## How far could Leica get?

One M240 owner reported that Leica Service in Wetzlar had given him a shutter count of **1,676**. Another said Leica had told him it couldn’t be done.

What if I bought a second-hand Leica from Leica?

AI checked **39 adverts** on Leica Classic, Leica’s own site for second-hand equipment. None of the 21 M240s had a shutter count. AI found **2,084** for an M-P 240, **629** and **946** for two M Monochroms (Typ 246), and **2,687** for an M262. The 946 became 964 if you read the very same advert in German.

Leica checks these cameras before putting them on sale. My guess is that the shop quotes a shutter count when Leica Service can establish it with some confidence. Otherwise they leave it out.

What struck me was how small all the numbers were. At six photographs per save even **2,687** would take up only **448 of the 512 slots**. On that reckoning, all the advertised counts would fit in a single unfinished journal, before the first A00A.

**I suspect that on this generation of Ms even Leica can get a reasonably accurate count from the camera alone only while the entire shooting history still fits in the first, as yet unfinished, R/K journal.**

Even then there’s a margin of error. Every so often R jumps in one direction or the other, and I’d be hard put to predict by how much.

Once the first journal has been overwritten, there’s no longer a complete sequence to work with. To estimate the shutter count from then on you have to make statistical assumptions, just as I did.

**24,238 photographs. One photographer.**

The two of us used the Leica very differently. You can see it in the error log and in just about every calculation AI and I did.

I could hardly claim to be a representative sample of Leica owners, and I was a particularly poor match for the first owner of my Leica. **My assumptions about him fit the figures. I can’t test them statistically with the data I have.**

I’ve no complaints whatsoever. The camera had a few scuffs and somebody had been rather barbaric with the sensor. I saw all that when I bought it. Fair enough. I’m absolutely delighted with the camera. The pictures are gorgeous.

Although lately I keep catching myself thinking that the perfect camera for me would probably be the black-and-white one. The M Monochrom. Typ 246…

If you have a question, please leave a [comment under the article](https://sawysockii.github.io/leica-m240-shutter-count/#comments). I’ll do my best to answer.

**P.S.** Remember the handgrip? I still don’t know whether the Leica Multifunctional Handgrip M (No. 14495) has a UART controller of its own. If you know anything about it, please let me know.

## Outro

AI and I spent two months looking for a lifetime shutter counter in the Leica M240. Going through the firmware function by function and examining every last one of the memory dumps took a full week of computer time.

And the lifetime cumulative counter?

Nowhere to be found.

The one tangible thing I have to show for all that work is [this interactive atlas of the functions in the M240 firmware](atlas.html).

The only running history of the camera’s use that AI and I could find was **the error log**, of all things.

As long as you’re still on the first R/K journal, you can get a reasonable idea of the shutter count. Take the same readings at face value after the journal’s been overwritten and you can be miles out.

If I’m right, the two A00As tell me when the Leica started its second and third R/K journals. I still had to work out how many pictures the first owner took in between.

Without the dates in **the error log**, I’d never have got as far as **6,482**. I also needed the date on his warranty card, the date I bought the Leica, the 0502 and the 280 in my first DNG, and a fair number of assumptions about what happened in between. It’s a statistical estimate, with a margin of error. Shorten my allowance after the last B004 from 172 days to 120 and the estimate drops by **1,408 photographs**. Still, in all reasonable scenarios, the first owner’s shutter count remains relatively modest (a little over **10,000 photographs** at most), which is precisely what I wanted to know. Sometimes a good estimate is better than nothing.

## The notebooks

I’ve put all the Jupyter notebooks together here for your convenience.

- [The handgrip and the SD card](notebooks/01_M240_SHOP.ipynb) — Connect the camera in PTP mode and run the notebook **one cell at a time**. The Leica writes the main flash dump to its own SD card. The optional control shot takes a real photograph.
- [Checking the main flash dump](notebooks/02_ANALYZE_ROM.ipynb) — Open the 64 MiB `ROM_DUMP.bin` or its ZIP. The notebook checks both copies of the settings, verifies their CRCs and writes `settings.json`.
- [Reading the controller over UART](notebooks/M240_DataFlash_Auto.ipynb) — This one needs the wired CP2102 adapter. Running its single code cell starts the exchange. It saves both directions, checks the 32 packets and writes a 32 KiB `*_DataFlash.bin` on success.
- [Reading both journals and doing the sums](notebooks/03_DATAFLASH_ANALYSIS.ipynb) — AI wrote this notebook so you can reproduce the article’s calculations using the dated entries and file numbers. If you have a 32 KiB DataFlash file of your own, you can also read both journals and export the tables to CSV and JSON.
- [Reading R from DNGs and camera JPEGs](notebooks/04_READ_R_FROM_DNG_AND_JPEG.ipynb) — Put the originals in one folder. The notebook lists each file and the R reading it can find in Leica’s MakerNotes.

The three analysis notebooks work offline. Put your files beside the corresponding notebook or enter their full paths. My camera’s memory dumps aren’t part of this download.

[The interactive firmware atlas](atlas.html) also works offline. Download the HTML file and open it in your browser.
