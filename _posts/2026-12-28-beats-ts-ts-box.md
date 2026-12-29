---
layout: post
title: "Spinning up new projects for the ears to move your feet"
date: 2026-12-28 23:30:00 -0600
categories:
description: "Beats-ts-ts Box turns your own mouth sounds into looping, scratchable beats you can save as an MP3. Free, in your browser, no sign-up."
image:
  path: /assets/images/beats-ts-ts-box-og.jpg
  width: 1200
  height: 630
  alt: "Beats-ts-ts Box in neon lights beside a chrome robot DJ with its hand on a record"
---

**New!** From the project lab of Bronius Motekaitis: <em>Beats-ts-ts Box</em>!

<div class="media-placeholder">
  <a href="https://beats.labs.bronius.com/"><img src="{{ "/assets/images/beats-ts-ts-box-og.jpg" | relative_url }}"
       width="1200" height="630"
       alt="Beats-ts-ts Box in neon lights beside a chrome robot DJ with its hand on a record">Drop the needle on this one</a>
</div>

In fourth grade, I got called out for whistling at my desk. Now, thanks to Claude Code, I finally have a dream drum machine of my own, and making noise is the whole point.

Say it out loud: *beats-ts-ts, beats-ts-ts*. There, you've already warmed up. <a href="https://beats.labs.bronius.com/">Beats-ts-ts Box</a> is my latest vibe coding project, a beat maker and live looper that runs on the noises you make with your mouth.

It's free, it runs in your browser, and there's no sign-up.

## What's in the box

- **Your mouth is the drum kit.** Seven pads come loaded with starter sounds. Hold one, make a noise, and that pad is now your noise.
- **Live looping.** Stack up to five rings of taps, beatboxing or singing.
- **It finds your beat.** The tempo comes from your first take, so you don't need a metronome. Snap tidies up your pad taps.
- **Every ring is a record.** Grab it, push it, flick it, scratch it.
- **Bass and reverb** on each ring.
- **Songs.** Keep as many as you like and switch between them.
- **MP3 export**, so your beat can leave the building.

## Get in and do your thing

1. Open <a href="https://beats.labs.bronius.com/">beats.labs.bronius.com</a> and press play. There's already a beat on the deck to mess with.
2. Hold any pad and make a sound to swap in your own. Say yes when it asks for the microphone.
3. For a clean slate, tap **Songs**, then **New song**.
4. Press **Record** and lay down your first take at any tempo. Hit **Stop on the 1** and it starts going around.
5. Press **Add ring** and layer another take over the top. Repeat until your feet move.
6. Scratch it up.

Headphones give you the cleanest recording. Tell the app you're wearing them in the settings, top right.

## Under the platters

For my fellow nerds: it's a static site hosted on Cloudflare, in plain JavaScript with no framework and no build step. The Web Audio API does the listening and mixing, a canvas draws the records, and LAME encodes the MP3 right there in the browser.

There's no app server behind it. Your songs live on your own device, in your browser's storage, and your recordings aren't uploaded anywhere. The flip side is that clearing your browser data clears your songs, so save an MP3 of anything you love.

Other storage options and integrations may come by request. If you want one, ask!

## Pass it on

Made something good? Or gloriously bad? Tap **MP3**, choose how many times around, save it, and share it on your socials. Tell folks where you made it, and send them to <a href="https://beats.labs.bronius.com/">beats.labs.bronius.com</a> to answer with a beat of their own 🎧
