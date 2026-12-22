---
layout: post
title: "LinkWrapped: Gift-Wrap a URL"
date: 2026-12-22 00:30:00 -0600
categories:
description: "Turn any link into a present they get to unwrap. LinkWrapped puts your URL and a personal card inside a shiny 3D gift box. Free, no sign-up."
image:
  path: /assets/images/link-wrapped-og.jpg
  width: 1200
  height: 630
  alt: "A gift box in red and white striped paper with a gold bow and a tag reading: For you, tap to unwrap"
---

**New!** From the project lab of Bronius Motekaitis, just in time for Christmas: <em>LinkWrapped</em>!

<div class="media-placeholder">
  <a href="https://link-wrapped.com/DpmvAJp"><img src="{{ "/assets/images/link-wrapped-og.jpg" | relative_url }}"
       width="1200" height="630"
       alt="A gift box in red and white striped paper with a gold bow and a tag reading: For you, tap to unwrap">Go ahead, unwrap this one</a>
</div>

Ever send somebody a really good link, and it lands in the chat looking like a parking ticket? <a href="https://link-wrapped.com">LinkWrapped</a> gift-wraps it. Paste in a URL, write a card, pick the paper, and send. What they get is a big, shiny 3D present with your card waiting inside.

It's free, and there's no sign-up for you or for them.

## How do you open presents?

You pick the paper, but the person opening it picks *how* it gets opened, just like in real life:

- **Emergency!** Rip it to shreds. Every tap tears off more paper.
- **Elegant.** Untie the bow, peel the tape, unfold the flaps, save the paper. (You know who you are.)
- **Efficient.** Just let me see it.

However they get there, the card rises out of the box with your message and a button to open the gift. It shows which site the link goes to before they tap.

## Under the wrapping

The first commit went in on a Sunday evening, and the site was live on Monday. I built it with Claude Code, looking at samples of paper and bows and picking favorites along the way.

For my fellow nerds: the gift is hand-written WebGL with no libraries. The ribbons and bows are real 3D meshes, and the whole gift page, renderer included, is about 9.5 KB gzipped, a fraction of the size of the picture at the top of this post. It all runs on a single Cloudflare Worker with a D1 database behind it.

## Go wrap something

A playlist, a video, a photo album, the online gift card you were about to paste into a text with no ceremony whatsoever: <a href="https://link-wrapped.com">wrap it up</a> and send it to somebody you like.

It's all Christmas paper for now, with more occasions on the list. Tell me what you think, and what you'd want to wrap next 🎁
