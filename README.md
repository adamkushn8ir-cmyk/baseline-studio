<p align="center">
  <a href="https://baselinestudio1.com"><img src="images/hero.webp" alt="The Baseline Studio home page: a forehand plays through as the page scrolls, and a skeleton draws itself onto the player" width="100%"></a>
</p>

<h1 align="center">Baseline Studio</h1>

<p align="center">
  <b>Film your tennis on your phone. See every shot, find out what to change, and turn the match into a film.</b>
</p>

<p align="center">
  <a href="https://baselinestudio1.com"><b>baselinestudio1.com</b></a> &nbsp;·&nbsp; free for now &nbsp;·&nbsp; works in your phone's browser
</p>

<p align="center">
  <a href="docs/analyse.md">Analyse</a> &nbsp;·&nbsp;
  <a href="docs/improve.md">Improve</a> &nbsp;·&nbsp;
  <a href="docs/create.md">Create</a> &nbsp;·&nbsp;
  <a href="docs/filming.md">Filming tips</a> &nbsp;·&nbsp;
  <a href="docs/how-it-works.md">How it works</a> &nbsp;·&nbsp;
  <a href="docs/testing.md">Testing</a> &nbsp;·&nbsp;
  <a href="docs/privacy.md">Privacy</a> &nbsp;·&nbsp;
  <a href="docs/timeline.md">Timeline</a>
</p>

---

I played tennis seriously for years and I coach it now. Most of what I know about my own swing came from someone standing next to me and telling me. Baseline Studio is my attempt to get that out of one phone video.

You upload a clip. It finds every shot, draws your body on every frame, measures the swing, tells you the one thing worth changing, and cuts the best of it into a film.

This repository is the tour. The app is live and its code is private.

<br>

## Analyse

**Every shot in the video, found, named and measured.**

<img src="images/analyse.webp" alt="Analyse on a forehand at contact: 48 mph swing speed, elbow 132 degrees, knee 141 degrees, with a skeleton drawn on the player" width="100%">

This is a real forehand of mine at contact. The app found 17 shots in 47 seconds of video, worked out which were forehands and which were backhands, and put the swing speed and joint angles next to each one.

<table>
<tr>
<td width="50%"><img src="images/six-frames.webp" alt="The stroke in six frames: ready, preparation, forward swing, contact, follow-through and recovery"></td>
<td width="50%"><img src="images/numbers.webp" alt="The numbers panel: elbow, knee, separation and lean at ready, turn, contact and finish"></td>
</tr>
<tr>
<td><b>Six frames.</b> The whole stroke on one screen, with an estimated ball speed. You can save it as one image.</td>
<td><b>Numbers.</b> Elbow, knee, shoulder and hip separation, and lean, at each stage of the swing.</td>
</tr>
</table>

If a frame isn't there, it says so. On this shot I was already moving, so there is no ready position, and the app tells me that instead of guessing one.

[More about Analyse →](docs/analyse.md)

<br>

## Improve

**One thing to change, said in one sentence and shown on you.**

<img src="images/improve.webp" alt="Improve on shot 19: As you hit, your hand was down at knee height. Meet the ball higher, between your waist and shoulder. A slider compares You with Improved" width="100%">

Every coach has met the player who was given nine corrections and remembered none. Improve picks one. It says what happened, what to do about it and how sure it is, then lets you drag between your frame and the same frame with the change made.

<table>
<tr>
<td width="42%"><img src="images/before-after.webp" alt="A slider moving between a forehand turn before and after the change"></td>
<td width="58%" valign="top">

**Four steps**

1. **Shot.** Pick one. Filter by forehand or backhand, or set a goal first.
2. **Change.** The one fix, marked *Clear* or *Likely*.
3. **Perfect.** Your own shot, played the better way, as three frames, every frame or a video.
4. **Ask.** Ask about the shot in your own words, typed or spoken.

When a shot is fine, it says *"Nothing clear to change on this shot"* and leaves it there. On one of my videos it said that, or close to it, for at least 20 of the 43 shots.

*The "after" side is a generated picture of the change, built on your own frame.*

</td>
</tr>
</table>

[More about Improve →](docs/improve.md)

<br>

## Create

**Say what you want. It cuts the film.**

<img src="images/create.webp" alt="Create: a box that says Describe the edit, three styles to choose from, the film preview and the timeline underneath" width="100%">

Type *"build me 30 seconds of my strongest shots"*, or press one of three styles. All three films below were cut by the app from the same footage.

<img src="images/styles.webp" alt="Three films playing side by side, made from the same footage in the Cool, Flashy and Cinematic styles" width="100%">

<table>
<tr>
<td width="50%"><img src="images/create-data.webp" alt="Match numbers: 5 rallies, 89 percent play time, longest rally 45.8 seconds, 29 forehands and 13 backhands"></td>
<td width="50%"><img src="images/library.webp" alt="The project library, with the newest project shown large"></td>
</tr>
<tr>
<td><b>The match in numbers.</b> Rallies, play time, shots per rally, forehands and backhands. Any rally exports on its own.</td>
<td><b>Your projects.</b> The newest one is the stage, and the rest line up underneath.</td>
</tr>
</table>

[More about Create →](docs/create.md)

<br>

## On your phone

<img src="images/phones.webp" alt="Create, Analyse and Improve on three phones" width="100%">

It's a website, so there is nothing to install. The phone version is laid out for a phone, with the main button always under your thumb.

<br>

## What's behind it

```mermaid
flowchart LR
    A([Phone video]) --> B[Find the people<br>and the player]
    B --> C[Read the body<br>on every frame]
    A --> D[Listen for<br>ball strikes]
    C --> E[Find each shot,<br>name it, time it]
    D --> E
    E --> F[[Analyse]]
    E --> G[[Improve]]
    E --> H[[Create]]
```

| | |
|---|---|
| **App** | Angular 22, TypeScript |
| **Server** | Node, Fastify, SQLite |
| **Reading the video** | ONNX Runtime models for people and pose, Silero VAD, Whisper, FFmpeg |
| **Making the film** | An editing engine of its own: rally cutting, beat matching, framing, graphics, sound |
| **Checks** | 1,164 test files, about 14,400 tests |
| **Started** | 10 August 2026, 4,500+ commits since |

The shot reading runs on the app's own server in the UK. [How it works](docs/how-it-works.md) goes through each stage, and [Testing](docs/testing.md) covers how I check that a reading is right.

<br>

## Questions

**Is it free?** Yes, for now.

**Who is it for?** Players, coaches, friends and family.

**Do I need an app?** No. It works in your phone's browser.

**Who can see my videos?** Only the people you choose.

**How long can a video be?** Up to 20 minutes, with 2 GB per account.

**Can juniors use it?** Yes, from 13. Under 18s need a parent to say yes before they can share.

<br>

## Try it

Film ten forehands from the side and put them in: **[baselinestudio1.com](https://baselinestudio1.com)**

The [filming tips](docs/filming.md) take a minute to read and make the biggest difference to what it can tell you.

---

<sub>Built by Adam Kushnir in London. © 2026 Adam Kushnir. All rights reserved. The pictures show the live app in December 2026, using my own footage. The speeds are estimates from video.</sub>
