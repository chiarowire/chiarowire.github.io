---
title: "How Does GPS Work on Your Phone? Satellites, Timing"
description: "How does GPS work on your phone? It listens for timed signals from satellites, then gets help from Wi-Fi and cell towers. Why it drifts in cities."
slug: how-does-gps-work-on-your-phone
kind: news
pubDate: 2026-12-29
cluster: hardware
keywords:
  - how does gps work on your phone
  - how does phone gps work
  - why is my gps location wrong
  - does gps use data
  - gps vs wi-fi location
draft: false
---

How does GPS work on your phone? Satellites high above Earth keep broadcasting radio signals, and your phone listens for them. It measures how long each signal took to arrive, turns that into a distance, and combines several distances to place you on the map. Wi-Fi, cell towers and motion sensors then fill in the gaps.

That's the short answer. Here's what happens when you open a map app, why the blue dot sometimes wanders, and why GPS can be hard on your battery.

## How GPS works on your phone: listening to satellites

GPS is "a satellite based radio navigation service" first built by the U.S. Department of Defense, as a [Microsoft Research report](https://www.microsoft.com/en-us/research/wp-content/uploads/2010/08/LEAG-report.pdf) on phone GPS explains. [Engadget](https://www.engadget.com/2338807/apple-carplay-fix-wrong-gps-location/) describes it the same way: a satellite network "owned and operated by the US government."

Each satellite sends its own signal toward Earth. Your phone doesn't talk back. It only listens, and it works out where you are from *when* each signal arrives. Radio signals travel at a known speed, so a tiny delay tells the phone how far away that satellite is.

Why does the phone need several satellites? In theory, three distances are enough to pin down a spot. But your phone's clock isn't perfectly in sync with the satellites' clocks, so the report notes that GPS needs four satellites to correct for that timing error. The system was designed so anyone with a clear view of the sky sees at least four, and usually six to eight.

Today's phones also listen to more than one satellite system. Apple's [iPhone 17 specs](https://www.apple.com/iphone-17/specs/), for example, list "GPS, GLONASS, Galileo, QZSS, BeiDou, and NavIC." Those are the U.S. system plus similar networks run by other countries and regions. More satellites in view usually means a better fix.

## Your phone doesn't rely on GPS alone

"GPS" on your phone is really a team effort. Apple says Location Services uses cellular, Wi-Fi, GPS and Bluetooth to work out where you are ([Apple Support](https://support.apple.com/en-us/102515)). On Android, Google's location system "combines signals from GPS, Wi-Fi, and cell networks, as well as accelerometer, gyroscope, magnetometer and other sensors," according to its [developer guide](https://developer.android.com/develop/sensors-and-location/location/battery).

Each source plays a different role:

| Source | What it's good for |
|---|---|
| GPS and other satellites | The most precise fix, outdoors with open sky |
| Wi-Fi networks nearby | Finding you indoors and in cities, using less battery |
| Cell towers | A rough, city-level position with very little battery |
| Motion sensors and compass | Tracking which way you're facing and moving between fixes |

Wi-Fi helps even when you aren't connected to it. Apple explains that iPhones with Location Services on periodically send the locations of nearby Wi-Fi hotspots and cell towers to Apple, which builds a database it uses to estimate positions. (That's a different job from connecting to the internet, which we cover in [how Wi-Fi works](../how-does-wi-fi-work/).)

The network also helps GPS get started. With "assisted GPS," the phone downloads hints about which satellites should be overhead. The Microsoft report says that can cut the time to a first fix to a few seconds, compared with about a minute for a GPS receiver working alone.

## Why is my GPS location wrong sometimes?

Things get in the way. Engadget says a signal can be "blocked or bounced" by mountains, bridges, trees or buildings, and that GPS is "useless inside a tunnel."

Apple puts it simply: GPS accuracy depends on how many satellites your device can see. When they're blocked, the iPhone falls back on Wi-Fi or cell networks until satellites come back into view. That handoff is why the blue dot can jump a block over in a downtown street, or drift while you're inside a big building.

Self-driving cars run into the same limits, which is why they lean on other sensors instead. We explain that in [how self-driving cars see the road](../how-do-self-driving-cars-see/).

## Why GPS can drain your battery

Precise location takes work. The Microsoft report calls GPS the most accurate location sensor but also "the most energy hungry." Google's developer guide says the same trade-off applies on Android: in general, "the higher the accuracy, the higher the battery drain." Its lower-power modes rely mostly on Wi-Fi and cell towers instead.

That's why turn-by-turn navigation, which needs constant, precise updates, tends to use more battery than an app that only checks your rough location now and then. Navigating in a hot car is also one of the common reasons a phone warms up, which we cover in [why phones get hot](../why-does-my-phone-get-hot/).

## Is this worth caring about?

Our take: for most people, GPS just works, and knowing how it works mainly explains its quirks. A wandering blue dot downtown or in a tunnel usually comes down to blocked satellites, not a broken phone. It matters most to people who navigate a lot, walk or drive in dense cities, or notice battery drain on long trips.

Curious about the other invisible signals in your pocket? Read [how Bluetooth works](../how-does-bluetooth-work/) and [how wireless charging works](../how-does-wireless-charging-work/), or browse our [Hardware](../topics/hardware/) explainers.
