<img src=".github/banner.webp" alt="Cookie Cutter: a game you play with your hand" width="100%">

# Cookie Cutter

**The cookie game from the famous series, played with your hand in front of a webcam.** The idea: the camera follows your finger while you trace the shape without breaking it.

Made in 2023 at a hackathon of the Microsoft Learn Student Ambassadors at KIIT.

## Where it stands

This is the hackathon state and it is **not finished**. The start, win and lose screens and the hand tracker are set up. The tracing part, which decides if you win, is still missing.

## How it works

A webcam game, stopped at the end of the hackathon.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Cookie Cutter works: Hold up a finger, then Find the hand, then Follow the shape, then Win or lose"></picture></a>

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
