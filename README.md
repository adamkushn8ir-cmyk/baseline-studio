<p align="center">
  <img src="images/logo.png" alt="Baseline Studio" width="360">
</p>

<p align="center">
  <strong>Film it. Analyse it. Raise your game.</strong><br>
  <a href="https://www.baselinestudio1.com">www.baselinestudio1.com</a>
</p>

Baseline Studio is a tennis video studio that runs in a phone browser. Film your tennis, upload it, and it finds every shot, shows you what to change, and cuts your matches into films.

It's live and free to use for now. The source code is private, so this page shows what it does and how it's built.

## Improve

Pick a shot, see what to change, then ask about it.

<img src="images/improve.webp" alt="The Improve screen: a forehand playing on the left, and every shot found in the video listed on the right" width="760">

## Analyse

Every shot, with the player's skeleton, the ball's path and the swing speed drawn over the footage.

<img src="images/analyse.webp" alt="The Analyse screen: a player mid-forehand with a skeleton and ball trail drawn on, and a swing speed of 41 mph" width="380">

## Create

Describe the film you want, or start from one of three styles: Cool, Flashy or Cinematic.

<img src="images/create.webp" alt="The Create screen: a box to describe the edit, and the three film styles" width="760">

## How it's built

| Part | Built with |
|---|---|
| Web app | Angular 22, designed for phones first |
| Server | TypeScript on Node.js with Fastify |
| Database | SQLite |
| Finding the player | YOLOX, run through ONNX Runtime |
| 3D body | Momentum Human Rig, an open body model from Meta |
| Speech | Whisper and Silero VAD |
| Video | FFmpeg |

**Footage stays on the server.** Shots, skeletons and speeds are worked out on Baseline Studio's own server in the UK. Videos aren't sent to another company to be analysed.

**Tests run throughout.** The project has more than 1,100 test files, covering everything from ball speed to how a screen fits on a phone held sideways.

---

© 2026 Adam Kushnir. All rights reserved. The name, logo and images may not be reused without permission.
