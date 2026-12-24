![Varad Naik · Robotics and embedded systems](./track.svg)

<p align="center">
<a href="https://github.com/17vrdnyk/Portfolio"><img alt="Portfolio" src="https://img.shields.io/badge/01-Portfolio-55eaca?style=for-the-badge"/></a>
<a href="https://github.com/17vrdnyk/RoboticsJobsInJapan"><img alt="Career Atlas" src="https://img.shields.io/badge/02-Career_Atlas-ff9977?style=for-the-badge"/></a>
<a href="https://17vrdnyk.github.io/Learn-Japanese-/"><img alt="Living Japanese" src="https://img.shields.io/badge/03-Living_Japanese-ff99bd?style=for-the-badge"/></a>
<a href="https://github.com/17vrdnyk/EyeGaze-Studio"><img alt="EyeGaze Studio" src="https://img.shields.io/badge/04-EyeGaze_Studio-78f2cd?style=for-the-badge"/></a>
</p>

## Featured project　／　注目のプロジェクト

### [EyeGaze Studio · Wearable gaze control](https://github.com/17vrdnyk/EyeGaze-Studio)

My final-year project explores hands-free computer control. A camera on the glasses tracks the pupil while an MPU6050 measures head turns. The wearer can point with their gaze and click by holding it steady or tilting their head.

卒業研究で、視線と頭の動きでパソコンを操作する眼鏡を開発しています。見つめるか、頭を傾けるとクリックできます。

**[Try the calibration preview](https://17vrdnyk.github.io/EyeGaze-Studio/)**　·　[How it works](https://github.com/17vrdnyk/EyeGaze-Studio#how-gaze-becomes-a-mouse-report)　·　[Build guide](https://github.com/17vrdnyk/EyeGaze-Studio/blob/main/docs/Windows.md)

## Robotics on the track　／　ライントレース

### [Five-sensor line follower](https://github.com/17vrdnyk/Line_follower_bot)

Five infrared sensors read a black line on a white track. An Arduino uses PID control to adjust the motor speeds as the robot moves through each turn.

赤外線センサーで黒いラインを読み取り、左右のモーターの速度を調整しながら走るロボットです。

```mermaid
flowchart LR
 A[Five IR sensors] --> B[Line position] --> C[PID controller] --> D[Motor speeds]
 D --> E[Robot motion] --> A
 style C fill:#54edcf,color:#091523,stroke:#118b85
```

## Tools for Japan　／　日本での仕事と日本語学習

| Project | What's inside |
| :--- | :--- |
| [Japan Robotics & Career Atlas](https://github.com/17vrdnyk/RoboticsJobsInJapan) | An offline atlas of robotics career options in Japan, with a shortlist and application tracker. Research snapshot from December 2026. |
| [Living Japanese](https://17vrdnyk.github.io/Learn-Japanese-/) | Browse conversation books, explore sample entries and practice with flashcards. |
| [JLPT N3 Anki deck](https://github.com/17vrdnyk/jlpt-n3-anki-deck) | Japanese flashcards with a guide to importing and customizing the deck and integrating Gemini. |

---

[Portfolio](https://github.com/17vrdnyk/Portfolio)　·　[All repositories →](https://github.com/17vrdnyk?tab=repositories)
