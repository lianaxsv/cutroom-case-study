# Cutroom portfolio content

Edit the text below any heading. Keep the headings unchanged so the website knows where each piece belongs. For links, edit the label inside square brackets and URL inside parentheses. Use ordinary plain text for paragraphs; blank lines are fine.

## Header — Name

Liana Veerasamy

## Introduction — Section label

University of Pennsylvania / CIS 4120 / Fall 2026

## Introduction — Title

Cutroom

## Introduction — Paragraph

Cutroom lets creators edit a talking video on their phone. They can find a mistake in the transcript, preview and undo a cut, move sections of the story, and export the edited video.

## Project details — Field label

My contribution

## Project details — Field label 2

Team

## Project details — Field label 3

Project

## Project links — Heading

Quick project links

## Project links — Link

[Lo-Fi Prototype](https://www.figma.com/design/1X1AgEPZAvMmaS7DYHopoj/Cutroom-%E2%80%94-Lo-fi-Wireframes?node-id=0-1&t=gfC8TVHpHtyzbelU-1)

## Project links — Link 2

[Hi-Fi Prototype](https://www.figma.com/design/x4TgXhuOxlgKVo3PNhlRxX/Cutroom-%E2%80%94-Editable-iOS-Hi-Fi-Prototype?node-id=0-1&t=epRoyu2F3YNKAGTq-1)

## Project links — Link 3

[Final Pres 4120](https://docs.google.com/presentation/d/1aIwMbyEp6zGbbwkrrrWBDjRNlQ5Rt9PcHOF75NuUtj4/edit?usp=sharing)

## Project links — Link 4

[Cutroom on GitHub](https://github.com/lianaxsv/cutroom)

## Problem — Section label

The problem

## Problem — Heading

The problem with timeline editing

## Problem — Paragraph

When someone records a video explaining a topic, the video tends to look almost identical from one second to the next. A mistake is easy to hear when you watch the entire video, but difficult to locate when you need to find it in relation to the timeline. Finding it, splitting the footage, and checking the result can mean replaying the same part of a video many times.

## Problem — Interview quote

“I probably spent more time going through the video to find the parts where I mess up than actually editing anything.”

## Problem — Quote source

Student club video editor, team research

## Problem — Image caption

Traditional timeline workflow, as shown in our final presentation. CapCut screenshot used for comparison.

## Research — Section label

Research

## Research — Heading

What creators actually wanted

## Research — Paragraph

We interviewed nine people with different levels of video editing experience. I conducted some of the interviews and brought the findings together in our project documentation. I was surprised by how often people brought up having to replay the same footage. They wanted help finding mistakes, but they still wanted to decide what to remove.

## Research — Subheading

Finding mistakes

## Research — Paragraph 2

Repeatedly watching footage to find a mistake was a common point of friction, especially when comparing similar takes.

## Research — Subheading 2

Control over cuts

## Research — Paragraph 3

Participants wanted to preview suggested cuts. Some pauses were intentional and made explanations easier to follow. 

## Research — Subheading 3

Rearranging footage

## Research — Paragraph 4

Rearranging clips and making precise trims on a phone were difficult, especially when edits affected audio as well as video.

## Design process — Section label

Design process

## Design process — Heading

Sketches to prototypes

## Design process — Paragraph

We began with individual sketches, and then brought these ideas together in the lo-fi flow. We kept the wireframes grayscale so we could evaluate navigation and the editing interactions before spending time on styling.

## Design process — Paragraph 2

In the high-fidelity prototype, we focused on making the result of each action visible. Our TA also pointed out that our original pacing controls were confusing, so we made it clearer how adjusting the pacing would affect the video.

## Transcript editing — Label

Transcript editing

## Transcript editing — Subheading

Editing through the transcript

## Transcript editing — Paragraph

Rather than having to scrub through the video to find a mistake, users can read through the transcript and tap a word to jump to that part of the video. We also highlight potential filler words, pauses, and retakes so users can easily identify them.

## Transcript editing — Paragraph 2

Users can preview a suggested cut before removing it and undo the edit if they change their mind.

## Transcript editing — Image caption

High-fidelity prototype: inspecting and undoing a word-level edit.

## Swipe review — Label

Review

## Swipe review — Subheading

Reviewing suggested cuts

## Swipe review — Paragraph

We separated suggestions into individual cards. The user swipes left to cut or right to keep, with an option to undo. Presenting one suggested edit at a time helps reduce decision fatigue, since users don't have to review a long list of cuts all at once.

## Swipe review — Image caption

High-fidelity prototype: two possible decisions in the review flow.

## Story structure — Label

Story structure

## Story structure — Subheading

Reordering content beats

## Story structure — Paragraph

We wanted users to be able to rearrange their videos without having to manually split and move multiple clips. We divided the video into sections based on what the creator was talking about. Users can then drag these sections into a different order, and the video updates accordingly.

## Story structure — Image caption

Moving a content beat while keeping its associated audio and video together.

## Compare and export — Label

Comparison and export

## Compare and export — Subheading

Comparing and restoring edits

## Compare and export — Paragraph

Before exporting, users can watch the original and edited videos side by side. We also show a list of the edits they've made so they can restore anything they've accidentally removed or decide to keep certain parts of the video.

## Compare and export — Image caption

High-fidelity prototype: reviewing the final edit.

## My contribution — Section label

My contribution

## My contribution — Heading

My role in Cutroom

## My contribution — Paragraph

I interviewed several of our participants and wrote most of the project documentation, including the research findings and how they influenced our design. I also implemented most of our initial web application.

## My contribution — Paragraph 2

My work on the web version included getting video import, transcription, transcript-based cuts and the edited video preview to work together. One of the harder parts was making sure that changing the transcript or rearranging sections actually changed the video playback, rather than just updating what appeared on screen.

## My contribution — Paragraph 3

We eventually moved to a native SwiftUI app because testing and iterating directly on an iPhone was easier. Much of the editing workflow I had built for the web version was reused as a foundation for the Swift version. I also helped test the editing behavior and identify issues with the transcript highlights and playback.

## Reflection — Section label

What I learned

## Reflection — Heading

Reflection

## Reflection — Paragraph

One of the things I found most interesting about this project was the difference between designing an interaction in Figma and actually implementing it. When we designed transcript editing, tapping a word to remove it seemed pretty straightforward. It wasn't until I started building the web application that I realized how much complexity was involved in making that interaction work.

## Reflection — Paragraph 2

In retrospect, I wish we had started implementing and testing some of our more ambitious features earlier. We spent a lot of time debugging toward the end of the semester, which limited how much feedback we could get on the working application. I would have loved to see how creators actually incorporated Cutroom into their everyday editing process.

## Reflection — Paragraph 3

Project visuals are from our team presentation and prototypes.

## Reflection — Label

© 2026 Liana Veerasamy

## Project details — Value 1

User interviews, research and documentation, lead implementation of the web prototype

## Project details — Value 2

Liana Veerasamy, Jason Fang, Advit Ranawade

## Project details — Value 3

Mobile video editor · Figma, SwiftUI

## Navigation — Research

Research

## Navigation — Design

Design

## Navigation — Reflection

Reflection

## Footer — Back to top

Back to top
