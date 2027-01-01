<img src=".github/banner.webp" alt="Cookie Cutter: a game you play with your hand" width="100%">

# Cookie Cutter

**The cookie game from the famous series, played with your hand in front of a webcam.** The idea: the camera follows your finger while you trace the shape without breaking it.

Made in 2023 at a hackathon of the Microsoft Learn Student Ambassadors at KIIT.

## Where it stands

This is the hackathon state and it is **not finished**. The start, win and lose screens and the hand tracker are set up. The tracing part, which decides if you win, is still missing.

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Cookie Cutter. What: A webcam game from a student hackathon. Your finger is the needle, the cookie must stay whole. Why: We wanted a game without a keyboard. Time ran out in the middle, so this is a start, not a game yet. How: 1. The idea. Your finger is the needle. Trace the shape in the cookie without breaking it. 2. What is there. The camera and the hand tracking are set up with OpenCV and cvzone. 3. What is missing. The middle: following the finger. The hackathon ended before we wrote it. 4. The two ends were drawn. Break the cookie, or survive the round."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. A student at a hackathon who wants to start with hand tracking. A teacher who needs a half-finished task for a workshop. Somebody who wants to finish it because the pictures and the camera are ready."></picture>

## How it works

A webcam game, stopped at the end of the hackathon.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Cookie Cutter works: Hold up a finger, then Find the hand, then Follow the shape, then Win or lose. One example, What was meant to happen: 1. You hold up a finger. 2. The camera finds the hand and the tip of the finger. 3. Not written yet: follow the line in the cookie. 4. Win or lose. Both pictures are ready."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Hold up a finger.** In front of the webcam. <sub>you</sub> [`main.py`](main.py)
2. **Find the hand.** OpenCV and cvzone. <sub>Camera</sub> [`main.py`](main.py)
3. **Follow the shape.** Trace the cookie, do not break it. <sub>Missing</sub> [`main.py`](main.py)
4. **Win or lose.** Both screens are ready. <sub>screen</sub> [`main.py`](main.py)

</details>

## Built with

Python, OpenCV and cvzone (hand tracking).

## Look at it

The pictures are inside `CookieCutter-main.zip`. Unpack it and run `main.py` from that folder:

```bash
pip install -r requirements.txt
python main.py
```

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
