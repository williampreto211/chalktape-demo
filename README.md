# Chalktape

**Turn game film into a plain summary of each play, and a picture of what the team could do instead.**

Chalktape is a web app for high school and college teams that film their games but don't have staff to break the film down. You give it a clip. It tags the players, spots the gap in the play, and shows who could move to close it.

[![Volleyball, rugby and soccer plays in Chalktape, each with a suggested change](demo.gif)](https://youtu.be/mt7ruSwQde0)

**[Watch the full demo with sound (1 min 14 s)](https://youtu.be/mt7ruSwQde0)** or see the [demo page](https://williampreto211.github.io/chalktape-demo/)

I designed and directed this project and built it with [Claude Code](https://claude.com/claude-code), which wrote the code. This page only holds the demo. The app and its code are private.

## What the demo shows

- Every player gets a tag that follows them, red or blue by team
- A short written summary of the play
- The same play on a tilted court or field, with the ground defenders can reach shaded in
- A suggested change, replayed so you can see who moves and where
- Notes on what could be wrong with the numbers

## Sports

| Sport | Status |
|---|---|
| Volleyball, rugby, soccer | Live |
| Basketball, football, baseball, field hockey, flag football, softball, ice hockey, lacrosse, water polo, tennis, wrestling | Coming soon |

A sport stays on the coming soon list until its tracking and advice hold up.

## Status: work in progress

Chalktape is not fully accurate yet.

- Its settings were tuned on the same sample clips you see in the demo, so new film will probably score lower.
- The player tags in the demo were corrected by hand.
- Distances and ball speeds are estimates. Ball speed has not been checked with a radar gun.
- The advice comes from rules written into the app. No coach has checked them yet.

## Built with

JavaScript, Node.js, SQLite, FFmpeg, [ONNX Runtime](https://onnxruntime.ai) and Apple Vision. Players are found with [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) by Megvii (Apache 2.0), a ready-made model I did not train.

## Credits and license

The clips are real games shared by their makers on Wikimedia Commons. The teams and people in them have no connection to Chalktape and have not endorsed it.

| Sport | Clip | By | License | Changes |
|---|---|---|---|---|
| Volleyball | [Paris Volley - Chaumont, 18 February 2014 - 26](https://commons.wikimedia.org/wiki/File:Paris_Volley_-_Chaumont,_18_February_2014_-_26.webm) | Shev123 | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) | Trimmed, sound removed, graphics added |
| Rugby | [2024 World Rugby Sevens Challenger Montevideo - Men's Saturday V3](https://commons.wikimedia.org/wiki/File:2024_World_Rugby_Sevens_Challenger_Montevideo_-_Men%27s_Saturday_V3.webm) | NaBUru38 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | Trimmed, sound removed, graphics added |
| Soccer | [Amateurfußball Torschuss von oben](https://commons.wikimedia.org/wiki/File:Amateurfu%C3%9Fball_Torschuss_von_oben.webm) | Maximilian Schönherr | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | Trimmed, cropped, sound removed, graphics added |

The voice is an AI voice from Google Gemini. The music was made for the demo with code.

`demo.mp4`, `demo.gif` and `poster.jpg` are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), as the rugby and soccer clips require. That license does not cover the Chalktape logo, or the app and its code, which are not included here.
