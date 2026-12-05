---
title: "How Do Self-Driving Cars See the Road? Explained"
description: "How do self-driving cars see? Lasers, cameras and radar build a 3D picture, a detailed map says where the car is, and AI predicts what everyone does next."
slug: how-do-self-driving-cars-see
kind: news
pubDate: 2026-12-05
cluster: ai-explained
keywords:
  - how do self-driving cars see
  - how do driverless cars work
  - what is lidar
  - how do robotaxis work
  - lidar vs radar vs cameras
draft: true
---

<!-- Publish note (Isagi, 2026-12-05). 1) Video pairing: Ostro's video on driverless cars is planned for Fri Jan 1, 2027 and may move. Follow "Video pairing" in queue/README.md: embed it only if it's in the channel's public feed today; otherwise publish with no embed. 2) No city counts, mileage totals, safety statistics, crashes, investigations or lawsuits in this post, on purpose: those change fast and some carry legal risk. Don't add any. 3) Delete this note once done. -->

How do self-driving cars see the road? They combine three kinds of sensors: lidar (lasers that measure distance), cameras and radar. Together these build a live 3D picture of everything around the car. A detailed map tells the car exactly where it is, and AI software predicts what other drivers, cyclists and people on foot will do next, then picks a safe path.

That's the short version. Here's what each part does, using Waymo's robotaxis as the example, since the company explains its own system in plain terms.

## How do self-driving cars see? Three senses at once

A human driver mostly uses two eyes. A self-driving car uses several different kinds of sensors, each good at something different. According to Waymo's description of [the Waymo Driver](https://waymo.com/waymo-driver/), the name it gives the self-driving system in its cars:

| Sensor | How it works | What it's good at |
|---|---|---|
| Lidar | Sends out laser pulses and times how long they take to bounce back | Builds a 3D picture of the surroundings, day or night |
| Cameras | A ring of cameras covering all 360 degrees | Reading color and detail, like traffic lights and construction zones, even from "hundreds of meters away" |
| Radar | Bounces radio waves off objects | Measuring how far away things are and how fast they're moving, even in rain, fog and snow |

**Lidar** works a bit like a bat's echo, but with light. Waymo says it "paints a 3D picture of the vehicle's surroundings" by firing laser pulses in all directions and timing their return. Because it brings its own light, darkness doesn't stop it.

**Cameras** see what lasers can't: the color of a traffic light, a hand-held stop sign, the cones of a work zone. Waymo says its cameras are built to handle both bright daylight and low light.

**Radar** uses radio waves rather than light. Waymo says it measures an object's distance and speed, and keeps working in rain, fog and snow.

## Why use three kinds of sensor?

Our read: because each one covers the others' weak spots. Cameras see color and detail but need light. Lidar sees shape and distance in the dark. Radar sees through weather that blurs the other two. Waymo says an onboard computer, built from server-grade processors and graphics chips, combines the data from dozens of sensors into one picture. (Those are the same kind of chips behind today's AI boom: see [why AI runs on gaming chips](../why-are-gpus-used-for-ai/).)

## How a self-driving car knows where it is

Your phone's map app finds you with GPS. Waymo says GPS "can lose signal strength," so its cars don't rely mainly on it.

Instead, before Waymo's cars drive in a new area, the company maps it in fine detail: lane markers, stop signs, curbs and crosswalks. While driving, the car compares that map with what its sensors see right now, which lets it work out exactly where it is.

Our read: this is one reason robotaxi services tend to open one city, or one part of a city, at a time.

## Predicting what everyone else will do

Seeing the road is only half the job. The car also has to guess what happens next. Waymo says its system uses AI to predict several possible paths for each road user around it, and that it accounts for the fact that cars, cyclists and pedestrians move in different ways. A person waiting on the curb might step out, or might not.

Then the car plans. Waymo says it combines the map, the objects it has spotted and those predicted paths to choose its route, speed, lane and steering, over and over as things change. (If you're curious how this kind of AI prediction differs from a chatbot, see [how ChatGPT works](../how-does-chatgpt-work/) and [what an AI agent is](../what-is-an-ai-agent/).)

## What it means for you

For most people, self-driving cars show up as robotaxis. Waymo calls itself "The world's first autonomous ride-hailing service," and its [home page](https://waymo.com/) points riders to its app. Whether a service like that runs where you live depends on the company and the city, and that changes over time, so the company's own site is the place to check its current service areas.

The mapping step above matters here too. Waymo's cars drive in areas Waymo has already mapped in detail, so a robotaxi isn't a car you can send anywhere the way you would drive yourself.

## Is it worth caring about?

Our take: yes, even if you never ride in one. Robotaxis come up in the news a lot, and knowing how the car "sees" (sensors that build a 3D picture, a detailed map and AI that predicts what people will do) makes those stories much easier to follow.

For more on AI that's moving into your car, see [Gemini on CarPlay](../gemini-carplay/), and browse the rest of [AI Explained](../topics/ai-explained/).
