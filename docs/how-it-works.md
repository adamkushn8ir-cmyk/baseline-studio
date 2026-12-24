[← Back](../README.md)

# How it works

One phone, one angle, no sensors. Everything comes out of the picture and the sound.

```mermaid
flowchart TB
    V([Your video]) --> P[Find people in the frame]
    V --> S[Hear the ball strikes]
    P --> Y[Follow the right player]
    Y --> K[Read the joints on every frame]
    K --> D[Lift them into 3D]
    D --> W[Measure the swing]
    S --> T[Find each contact]
    W --> T
    T --> N[Name the shot:<br>forehand, backhand, serve]
    N --> M[[Analyse:<br>speeds, angles, six frames]]
    N --> I[[Improve:<br>the one change]]
    N --> R[Group shots into rallies]
    R --> C[[Create:<br>the film]]
```

## Finding you

A detector finds everyone in the picture. If it isn't obvious which one is you, you tap yourself once. From then on it follows you by where you are and what you're wearing.

## Reading the body

A pose model marks the joints on every frame. That gives a flat drawing, which isn't enough to measure an angle, because an elbow pointing at the camera looks straight. So the drawing is lifted into three dimensions. Your bones don't change length during a video, and holding them steady over thousands of frames pins down the depth.

When a joint is hidden or blurred, its reading is marked as unsure, and unsure readings don't get turned into advice.

## Finding the shots

A strike makes a sharp sound, and the arm moves fastest around it. The app lines the two up. Sound alone would catch the player on the next court, and movement alone would count practice swings.

The four moments on the timeline (ready, turn, contact and finish) are then placed around each contact.

## Speeds

Swing speed comes from how fast the racket hand is moving in real distances, using your body as the ruler. Ball speed is followed frame by frame where the ball can be seen. Both are estimates, which is why ball speed is shown with a ≈.

## Choosing the one change

Each measurement has a range that most strong players fall in. Improve looks at what's outside its range, by how much, and how certain the reading is. The worst one it's sure about becomes the sentence you see. If nothing qualifies, it says so.

## Understanding the edit

The Create box works out what you're asking for: which shots, what length, what order, which effect. It turns that into an edit plan. Every sentence in the in-app guide is run through the real thing by a test, so the guide can't suggest something that doesn't work.

## Cutting the film

The editing engine decides where each rally starts and ends, keeps the player in the frame, places cuts on the beat, adds the graphics and sound, and renders with FFmpeg. A second pass reads the finished plan against a set of editing rules and recuts where it finds a fault.

## Built with

| Part | Used for |
|---|---|
| Angular 22, TypeScript, RxJS | The app |
| Node, Fastify, Zod | The server |
| SQLite | Accounts, projects and readings |
| ONNX Runtime | Running the models on the server |
| YOLOX | Finding people |
| Whisper, Silero VAD | Turning speech into words, and hearing when someone is talking |
| MHR body model | The 3D body |
| Sentence embedding models | Matching what you type to what the editor can do |
| FFmpeg | Reading and rendering video |
