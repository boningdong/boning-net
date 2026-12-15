---
layout: project-detail
title: RedenCut
subtitle: An open-source podcast editor powered by local AI.
date: 2026-09-21
cover: /assets/img/projects/redencut/misty-sunset.jpg
external-link: https://redencut.app/
featured: true
featured-order: 0
tags:
  - software
  - ai
  - system-design
  - ui-ux
  - audio-processing
---
Edit your podcast like a document.

RedenCut is a free, open-source podcast editor that lets you edit conversations through their transcripts.
Powered by local AI, it brings transcription, speaker recognition, and multitrack audio editing together without subscription fees.

![RedenCut showing a three-speaker transcript, three bookmarked topics, and three shaded cuts on the waveform.](/assets/img/projects/redencut/overview.webp)

::: featured-link
[Visit RedenCut](https://redencut.app/)
:::

# Motivation

At the end of 2025, two friends and I started a podcast called 《熟了吗》 (Are We Familiar?) on Xiaoyuzhou FM.
We get together to share funny stories from our lives and discuss whatever happens to be a hot topic at the time.

Originally, I thought recording an episode would take the most effort.
As it turned out, the three of us could easily spend over 20 hours just editing it.

Since we were editing a conversation, I figured it would be much easier to read through a transcript and cross out the words we didn't want to keep.
Unfortunately, the few editors I found that supported this weren't free.

After some research, I realized I could run transcription models on my own computer without paying for a cloud service.
So I decided to build an editor for our podcast and named it RedenCut, after the German verb *reden*, meaning “to talk.”

# Design for Podcast Editing

## Fine-Tuning Cuts with Redact

Reading the transcript makes it easy to decide what to cut.
Figuring out exactly where to cut is another story.

For example, to remove an “um” in CapCut, I'd split the clip twice and delete the portion in between.
But what if I cut a little too much?
Just to bring back 100 milliseconds of audio, I'd have to move the clips apart, adjust the edge, and put them back together again.

That got me thinking: why delete it in the first place?
With **Redact**, I can select a few words in the transcript and simply cover the corresponding audio.
Then I can listen to the cut and drag either edge of the covered region to fine-tune it.

![Splitting and deleting separates the recording into two clips. Redact keeps the clip intact so I can drag the edge of the shaded region to restore 100 milliseconds.](/assets/img/projects/redencut/redact.svg)

## Smoothing Cuts with Automatic Crossfades

We also used to go through the entire episode one more time just to add crossfades by hand.
Now RedenCut applies one automatically at each cut.

![RedenCut’s crossfade controls above a shaded cut, with a fade curve at each end.](/assets/img/projects/redencut/crossfade-dark.webp "Adjusting the crossfade at the edges of a redaction")

## Editing Multiple Recordings

With three people talking, there are times when I want to keep what one of us said and cut out the other two voices.
I designed RedenCut so I can link the individual microphone recordings to the mix and edit them together.
When I want to hear just one person, I can replace that part of the mix with the same passage from their microphone without having to line up the recordings again.

![The main mix and three linked microphone tracks, with the same interval highlighted in the mix and on Mic C.](/assets/img/projects/redencut/linked-tracks.webp "Replacing a passage in the mix with audio from Mic C")

# Engineering Challenges

Going into this project, I had no background in audio editing.
Although I relied on AI coding agents to implement most of the features, I still had to learn how sampling, encoding, and decoding work to make design decisions.
Along the way, I also set up a Docker environment where the agents could run the app and test their own changes.

Once we started editing our own episodes, I realized how slow the editor could get.
For example, when I zoomed out to see an entire episode, thousands of audio samples would end up on the same pixel.
Rather than drawing them individually, I cached the minimum and maximum amplitudes at several resolutions and let the editor pick one based on the zoom level.

By the time we finished editing an episode, we sometimes had over 500 redactions.
Even moving a single clip could make the editor lag.
To address this, I cached the results of the overlap calculations and avoided redrawing redactions that hadn't changed.

::: featured-link
[View source on GitHub](https://github.com/boningdong/RedenCut)
:::

# Reflection

With transcript editing, Redact, and automatic crossfades, the three of us now spend about one to five hours in total editing an episode, depending on its length.

What I didn't expect was how much I'd enjoy designing the user experience.
When I'm fine-tuning a cut, the only thing I really want to think about is whether the conversation sounds natural.
I don't want to have to figure out which clips to move first.

That's probably the biggest change in how I think about UI/UX design.
As much as I appreciate a good-looking interface, I care even more about how much it takes off the user's mind.
