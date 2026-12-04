---
layout: post
title:  "You can just fix washer displays"
date:   2026-11-12 00:00:00 -0500
tags: ai claude home-assistant esphome iot
---

After the success of my [other Claude-driven IoT projects](https://movermeyer.com/tags#iot)...

**Q:** What else in my house has Wi-Fi that I've never used?

**A:** My washer and dryer.

Now that I have an isolated IoT network set up properly, I've been thinking about all the things in my house that technically have Wi-Fi, but that I've never connected. One of those is my LG washer-dryer pair.

The washer is an especially interesting candidate, because its display is broken. Most of the segments don't light up, which makes it very hard to tell what you've actually selected.

![The LG washer's control panel in the middle of a cycle. Only some segments of the time display light up, so 1:16 comes out as an unreadable jumble.]({{ "/assets/img/washer_broken_display.jpg" }})

> *Good luck!*

I had looked into replacing the screen, by sourcing replacement parts from a parts retailer, but that was going to be several hundred dollars.

### Keeping it local

The washer and dryer want to connect to their manufacturer's cloud (LG ThinQ). I'd rather keep everything local.

And (of course) there's an open-source project, [rethink](https://github.com/anszom/rethink), that has reverse-engineered the protocol. It pretends to be LG's cloud on the local network, and publishes everything to Home Assistant.

But rethink didn't understand my specific washer. It decodes each machine's messages based on its exact model ID, and mine wasn't on the list. So I had Claude walk me through pressing all the buttons and turning the dial through every cycle, one at a time, while it watched the raw messages coming in to figure out what each one does. It turns out that my washer matches a different washer that's already mapped, so the fix was to tell rethink to treat mine like that one. I've [sent the change upstream](https://github.com/anszom/rethink/pull/328).

(The dryer was even easier: someone else already had an open pull request for the exact same model.)

Now when I change the dial, even though the display is broken, I can still see what's being selected in Home Assistant, which is pretty nice.

<p><img src="{{ "/assets/img/washer_home_assistant.png" }}" alt="The Laundry dashboard in the Home Assistant app: the washer is Washing, on Tub Clean, with 76 minutes left and a Pause button. The dryer is Off." width="50%"></p>

### Notifications

With the machines in Home Assistant, I also had Claude add an "automation". I now get a notification on my phone when the washer or the dryer finishes.

Reviewing the code of the automation, I noticed that Claude had added a second trigger, besides "When the washer/dryer stops".
It took it upon itself to add "if the washer finished 15 minutes ago and the dryer hasn't started yet, send another notification". I was initially skeptical of this one, but I've decided that I like it.

These notifications are great. When I talk about my recent IoT escapades, these are what people say they wish they had the most.

### A new display

I could see the chosen cycle on the washer in Home Assistant using my phone. But then I remembered that I have a spare microcontroller, and a little 0.96" OLED screen in my electronics drawer. So I had Claude tell me how to wire them together, design a UI, write the firmware and flash the microcontroller.

It gets the washer's state from Home Assistant, and shows the cycle, what the washer is doing, the time remaining, enabled options, the temperature, spin, and soil settings. It goes blank when the washer is off, so the screen doesn't burn in. Claude one-shot the design and now I have a replacement physical display.

![A small two-tone OLED screen on a breadboard, wired to a NodeMCU board. It shows "Tub Clean" and "Washing" across the top, 1:16 remaining in large digits, a STEAM tag, and Med for the spin speed.]({{ "/assets/img/washer_oled_display.jpg" }})

I placed it on a shelf above the washer, so you can see it when choosing the cycle.

It feels as if the washer has been restored. 🎉
