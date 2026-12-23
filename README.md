<a href="https://suleymankilinc.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Süleyman Kılınç: software engineering student at Fırat University, Erasmus+ in Częstochowa from February 2027, open to summer 2027 internships" src="assets/banner-light.svg" width="100%">
  </picture>
</a>

## 👋 About me

Software engineering student at Fırat University, Turkey. From February 2027 I
will be on an Erasmus+ exchange at Częstochowa University of Technology, Poland.

I like projects where the answer can be measured, and where I have to find out
how wrong my first model was. Most of my READMEs have a section on what the
numbers do *not* show.

**Looking for:** a software engineering internship for summer 2027.
Write to me at **[kilincsuleyman.dev@gmail.com](mailto:kilincsuleyman.dev@gmail.com)**.

<p>
  <a href="https://suleymankilinc.com"><img src="https://img.shields.io/badge/website-suleymankilinc.com-a78bfa?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://suleymankilinc.com/blog"><img src="https://img.shields.io/badge/blog-write--ups-22d3ee?style=for-the-badge&logo=rss&logoColor=white" alt="Blog"></a>
  <a href="https://perfhub.suleymankilinc.com"><img src="https://img.shields.io/badge/PerfHub-live-2ea44f?style=for-the-badge&logo=speedtest&logoColor=white" alt="PerfHub live"></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img alt="" src="assets/divider-light.svg" width="100%"></picture>

## ⭐ Featured: PerfHub

A web app that estimates how fast a given CPU, GPU and RAM combination runs
each game in a catalogue of 176. The prediction runs in the browser; there is
no server behind it.

[![PerfHub results for a Ryzen 5 7600 with an RTX 4070](https://raw.githubusercontent.com/SuleymanKilincc/perfhub-ai/main/screenshots/results.png)](https://perfhub.suleymankilinc.com)

- **A model, not a lookup table.** It models frame time (the slower of the CPU
  and the GPU sets the pace), with separate models for VRAM spill, ray tracing,
  upscaling and frame generation, checked against 948 recorded benchmark results.
- **Accuracy is published, including where it fails.** The fitted benchmarks,
  the held-out sets and every known gap are written up in
  [CALIBRATION.md](https://github.com/SuleymanKilincc/perfhub-ai/blob/main/CALIBRATION.md).
- **Two implementations kept honest.** The engine exists in Python and
  TypeScript, and a conformance test compares them on every push.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

## 🧩 Projects

<table>
<tr>
<td width="50%" valign="top">

### 🎙️ [Halcyon](https://github.com/SuleymanKilincc/Halcyon)
A fully local voice assistant in Turkish and English. It listens, thinks with a
local model, uses tools and starts speaking before the answer is finished;
you can interrupt it. First audio in 1.1 to 1.6 s on a laptop GPU.

<a href="https://github.com/SuleymanKilincc/Halcyon"><img src="assets/halcyon-demo.gif" alt="Halcyon reads two files of a project, lists the two wrong sensor readings in a table, and asks before it saves them to a new file" width="100%"></a>
<sub>Five moments of one conversation, with the model running on the laptop.</sub>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"> <img src="https://img.shields.io/badge/faster--whisper-412991?style=flat-square" alt="faster-whisper">

</td>
<td width="50%" valign="top">

### 📌 [pinpoint-ui](https://github.com/SuleymanKilincc/pinpoint-ui)
Click any element in your app and get a short, exact prompt for a coding agent:
selector, styles and, in React, the source line. About 81% fewer tokens than
pasting the page markup. Zero dependencies, open source.

<a href="https://suleymankilinc.com/tools"><img src="assets/pinpoint-demo.gif" alt="Pinning the Export button in the live demo: the note goes in and a 237-token prompt with its selector, path and styles comes out" width="100%"></a>
<sub>Recorded on the live demo at suleymankilinc.com/tools.</sub>

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/DOM-no_framework-555?style=flat-square" alt="No framework"> <img src="https://img.shields.io/badge/status-v0.1-orange?style=flat-square" alt="v0.1">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏮 [Paper Lantern Studio](https://github.com/SuleymanKilincc/paper-lantern-studio-db)
Learn PostgreSQL in 30 days by growing the database of a small game studio.
Each day explains why before showing the SQL, and the
[companion site](https://database.suleymankilinc.com) runs PostgreSQL in the browser.

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"> <img src="https://img.shields.io/badge/PGlite-in_browser-336791?style=flat-square" alt="PGlite">

</td>
<td width="50%" valign="top">

### 🏁 [TuneShop](https://github.com/SuleymanKilincc/TuneShop)
Management system for a car tuning workshop, with a performance engine that
computes power, 0 to 100, top speed and a dyno curve for every build, quotes as
PDF and an AI advisor that checks its picks with the engine. *(Turkish UI)*

<img src="https://img.shields.io/badge/C%23-.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C# .NET 10"> <img src="https://img.shields.io/badge/WinForms-DevExpress-FF7200?style=flat-square" alt="WinForms DevExpress"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [prism-review](https://github.com/SuleymanKilincc/prism-review)
A local-first pull request review assistant built by team Localhost at
Hacktoberfest Elazığ Hack Day. An open-weight model on your own machine makes
a first pass; a person makes the decision.

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"> <img src="https://img.shields.io/badge/hackathon-prototype-e11d48?style=flat-square" alt="Hackathon">

</td>
<td width="50%" valign="top">

### 🧪 [blog-experiments](https://github.com/SuleymanKilincc/blog-experiments)
The code and data behind each post on [my blog](https://suleymankilinc.com/blog),
so every number can be rerun: reverse engineering with AI, and a check on
claims about AI and encryption. Every comparison has a control.

<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/reproducible-yes-2ea44f?style=flat-square" alt="Reproducible">

</td>
</tr>
</table>

<details>
<summary><b>More projects and coursework</b></summary>
<br>

| Project | What it is |
|---|---|
| [Saglikta-Yapay-Zeka-Tani-Sistemi](https://github.com/SuleymanKilincc/Saglikta-Yapay-Zeka-Tani-Sistemi) | A chest X-ray classifier (MobileNetV2 transfer learning) behind a Flask web app, with PostgreSQL records and PDF reports. A learning project, not a medical device. *(Turkish)* |
| YMH219 course apps | Nine C# Windows Forms apps from my object-oriented programming course: a [TCP chat](https://github.com/SuleymanKilincc/YMH219-ChatApp), a [local LLM chatbot](https://github.com/SuleymanKilincc/YMH219-Chatbot), [face recognition](https://github.com/SuleymanKilincc/YMH219-FaceRecognition), [image classification with ML.NET](https://github.com/SuleymanKilincc/YMH219-ImageClassifier), [speech](https://github.com/SuleymanKilincc/YMH219-SpeechApp), a [translator](https://github.com/SuleymanKilincc/YMH219-Translator), a [notepad](https://github.com/SuleymanKilincc/YMH219-NotepadApp), a [key event logger](https://github.com/SuleymanKilincc/YMH219-KeyEventLogger) and a [Flappy Bird-style game](https://github.com/SuleymanKilincc/YMH219-FlappyBird). *(Turkish)* |
| [Donanim-ve-Oyun-Benchmark-Hesaplamasi](https://github.com/SuleymanKilincc/Donanim-ve-Oyun-Benchmark-Hesaplamasi) | A Java console app that scores CPU and GPU pairs and finds the bottleneck. The first, much simpler take on the question PerfHub answers. *(Turkish)* |
| [Java-Monopoly-Game](https://github.com/SuleymanKilincc/Java-Monopoly-Game) | A console Monopoly clone for up to four players, written while learning Java collections and object-oriented design. *(Turkish)* |

</details>

## 🛠️ Skills

<p>
  <img src="https://skillicons.dev/icons?i=python,java,cs,dotnet,ts,react,postgres,sqlite,docker,git,github,fastapi,flask,unity,blender&theme=dark&perline=15" alt="Python, Java, C#, .NET, TypeScript, React, PostgreSQL, SQLite, Docker, Git, GitHub, FastAPI, Flask, Unity, Blender" />
</p>

| | |
|---|---|
| **Comfortable without assistance** | Java (the [Monopoly game](https://github.com/SuleymanKilincc/Java-Monopoly-Game) and the [hardware benchmark](https://github.com/SuleymanKilincc/Donanim-ve-Oyun-Benchmark-Hesaplamasi) console apps), Python, SQL and PostgreSQL basics, Git |
| **Used in projects built with AI assistance** | TypeScript and React, FastAPI, Flask, Docker Compose, GitHub Actions, TensorFlow and Keras, local LLMs with Ollama |
| **Learning now** | C# and .NET (WinForms, EF Core), relational design in PostgreSQL |
| **Also** | Blender and Unity, graphic design |

**How I build.** I decide what to build and measure, check the results and test
on real hardware. Much of the code is written with Claude Code, and I say so openly.

## 🔭 Currently

- 📈 Measuring and refitting PerfHub's model against more games and graphics cards
- 📌 Trying pinpoint-ui in real projects before a wider release
- 🎓 Finishing the fall term and preparing for Erasmus+ in Częstochowa, February 2027

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img alt="" src="assets/divider-light.svg" width="100%"></picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SuleymanKilincc/suleymankilincc/output/snake-dark.svg">
    <img alt="My contribution graph, eaten by a snake" src="https://raw.githubusercontent.com/SuleymanKilincc/suleymankilincc/output/snake-light.svg" width="100%">
  </picture>
</p>
