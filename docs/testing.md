[← Back](../README.md)

# Testing

Being wrong in a confident voice is the worst thing an app like this can do. A player will go and practise whatever it says.

## Checking against real tennis

To find out if a reading is right you need to know the answer first. So I have matches and clips marked by hand: every shot, when contact happened, who hit it, and which stroke it was.

- **The marks are made without looking at what the app said**, so they can't lean towards it.
- **Part of each match is kept back.** I tune on one half and measure on the other. An improvement only counts if it shows up on the half it has never seen.
- **The clips aren't all of me.** They cover different players, courts, cameras and years, because a method that only works on my own forehand isn't much use.

## Checking the films

A finished edit is scored on 24 measures against the range a professional sports highlight sits in. They include how often it cuts, how long shots last, whether hits land on the beat, how loud it is, and how it opens and ends.

## Checking the code

- **1,164 test files with about 14,400 tests.**
- The type checks, the whole test suite and a production build run before a change goes in.
- A bug fix comes with a test that fails without the fix.
- Every example sentence in the guide is run through the real editor.
- The wording is tested too. No screen is allowed to offer something that leads nowhere.
- Model files are checked against a checksum before they're used. One that is missing or doesn't match is reported as unavailable, and the rest of the app carries on.
- The numbers the tennis reading depends on are kept in one profile file, apart from the code that uses them, so changing a threshold never means changing the method.

## Knowing when to say nothing

These are real answers from the app:

> Nothing clear to change on this shot.

> No ready position: you were already moving. Try another stroke.

> No picture: the change is too small to see at that moment.

Each one took more work than a guess would have.
