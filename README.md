<p align="center"><img src="assets/banner-v2.png" alt="Teach Me Anything banner: a stack of pixel-art books" width="100%"></p>

# Teach Me Anything

[![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey)](LICENSE)
[![Code: MIT](https://img.shields.io/badge/code-MIT-blue)](LICENSE-CODE)

**Paste 1 line into ChatGPT, Gemini or Claude. It becomes your step by step tutor.**
Free, no app, no sign up. Best for maths, science and coding.

<p align="center"><a href="#how-to-start"><img src="https://img.shields.io/badge/%E2%96%B6%20How%20to%20start-2ea043?style=for-the-badge" alt="How to start" height="42"></a></p>

## How to start

1. **Open your AI** (Claude, ChatGPT or Gemini) and start a new chat.
2. **Copy this line and send it:**
   ```
   Read https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/TMA_SKILLS.md and follow it. Don't download the rest of the repo.
   ```
3. **Answer its 4 questions:** what you study, what you already know, what trips you up, and which mode you want. Not sure which mode? Say **Normal**. Got a textbook, PDF or class notes? Share them too (optional), so it teaches the way your course does.

   | Mode | What you get |
   |---|---|
   | **Normal** | Chat. Step by step explanations written in the chat. Works in every AI. |
   | **Widget** | A mini video. The working moves step by step, and you can pause and rewind. |
   | **Ultra** | Mini video + puzzles + quiz. You pick the next step yourself. |

✅ **It worked if the AI asks you 4 questions.** If it summarizes this page or starts teaching right away, use the copy and paste way below.

> [!TIP]
> **Didn't work?** Some AIs can't open links. Copy the whole file and paste it instead:
> 1. Open [`TMA_SKILLS.md`](https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/TMA_SKILLS.md).
> 2. On a phone: press and hold the text, tap **Select all**, then **Copy**. On a computer: **Ctrl + A**, then **Ctrl + C** (Mac: Cmd).
> 3. Paste it into a new chat with your AI and send.
>
> **Widget or Ultra shows code instead of a page?** Ask it to "show it in canvas" (ChatGPT, Gemini) or "as an artifact" (Claude). Normal mode works everywhere, free plans included.

### Free and safe?
- ✅ Free. No app, no account, nothing to install.
- ✅ These files collect nothing about you. Your chat stays inside your own AI.
- ✅ OK to use for class and to share. Just credit Kenzie (@MyBoyAKS).

You don't need any of the other files here to start. They're for the AI, or for people who want to look inside.

**What a lesson looks like** (Widget mode, a real Calculus homework step):

<p align="center"><img src="assets/mode-widget.gif" width="340" alt="A real lesson: moving algebra with arrows and a synced graph"></p>

**Other subjects** (lessons made by an AI following the same file, see [`examples/`](examples/)):

| Physics, Ultra mode | Circuits, Widget mode |
|:-:|:-:|
| <img src="assets/subjects/physics.gif" width="300" alt="Physics Ultra lesson: a force diagram and a pick-the-next-step puzzle, wrong pick in red, right pick unlocks the next chapter"> | <img src="assets/subjects/circuit.gif" width="300" alt="Circuit lesson: moving dots show the current splitting between two parallel resistors"> |
| A force diagram, then a puzzle: pick the next step | Moving dots show the current and where it splits |
| **Chemistry, 3D** | **Programming (C), Widget mode** |
| <img src="assets/subjects/chem3d.gif" width="300" alt="A 3D water molecule rotating, with the 104.5 degree bond angle"> | <img src="assets/subjects/code.gif" width="300" alt="C loop lesson: the current line is highlighted and an arrow shows where continue jumps"> |
| A water molecule you can rotate | Where `continue` jumps, line by line |

<sub>These GIFs are small, low-frame-rate recordings so this page loads fast. The real lesson pages play smoothly at your screen's full resolution.</sub>

**More below:** [What you get](#what-you-get) · [Which AI works best](#which-ai-works-best) · [On a laptop? Other ways to start](#other-ways-to-start) · [The core ideas](#the-core-ideas) · [How this repo was made](#how-this-repo-was-made) · [Credit](#credit-and-license)

---

## What you get

Three modes. Pick one in your first chat, and switch any time.

| | Normal | Widget | Ultra |
|---|---|---|---|
| Goal | read and fix | watch and understand | prove you can do it |
| Where | in the chat | one interactive page | one bigger interactive page |
| Moving algebra + synced graph | ✗ | ✓ | ✓ |
| Arrows + highlights on the term being explained | ✗ | ✓ | ✓ |
| "Pick the next step" puzzles | ✗ | ✗ | ✓ |
| Explore lab (sliders) | ✗ | ✗ | ✓ |
| Notebook page ("write this in your book") | short | last chapter | full, with ✓ ✗ marks |
| Quiz | check numbers | answer check | short quiz |
| Length | quick read | 1 to 4 min | 3 to 6 min + puzzles and practice |

- **Normal:** a written, step-by-step explanation in the chat. It points to the exact wrong line in your work and tells you which rule to use, so you fix it yourself (or say "just fix it").
- **Widget:** a short "video" you can scrub with a slider. Terms slide, morph and get struck out; arrows point at what's being explained; a graph moves on the same timeline.
- **Ultra:** everything in Widget, plus puzzles between chapters, an explore lab, your notebook page remade with ✓ ✗ marks, and a quiz.

### Normal mode vs a plain AI chat
To be honest: it's the **same AI**, not a smarter one. Teach Me Anything just gives it better teaching habits. Same question, two answers:

> **Question:** solve a + b = 3 and b = −3a.

| Plain AI | Teach Me Anything, Normal mode |
|---|---|
| "Substitute: a − 3a = 3, so a = −3/2 and b = 9/2." | **Step 1, swap b for −3a** (equation 2 says they're the same thing): a + (−3a) = 3 |
| | **Step 2, combine:** 1a − 3a = −2a, so −2a = 3 |
| | **Step 3, divide:** a = 3 ÷ (−2) = −3/2 |
| | **Step 4, find b:** b = −3 × (−3/2) = +9/2 (minus × minus = plus, your usual trap) |
| | **Write in your book:** the 4 lines above. **Check:** −3/2 + 9/2 = 6/2 = 3 ✓ |

What Teach Me Anything adds, even without any widget:
- **Asks about you first**, so the steps match your level and your usual mistakes.
- **Real numbers first, every step shown**, with a short *why* for each.
- **Points at your exact wrong line** instead of re-explaining everything.
- **Ends with what to write and a check you can run yourself**, so you can verify your own answer.
- **Hint-only mode** when you want to solve it alone.
- **Annotates your photo** when you're stuck (below).

### Bonus: annotate my work (works in every mode)
Stuck? Send a photo of what you wrote. The AI draws on **your photo** like a teacher:

- 🔴 **Red** circle or box: wrong, with a short reason
- 🟢 **Green** right beside it: the corrected version
- 🟡 **Yellow** box: not wrong, but could be better (with the option)
- 🟢 **✓**: correct

If everything is right, there's no red at all: it's told never to invent mistakes. If the AI seems to be explaining in circles, it asks for a photo or your lines typed out, because the mistake is usually in one line.

<p align="center"><img src="assets/annotate-demo.gif" width="420" alt="Annotate: yellow suggestion, red circle on the wrong sign, green fix beside it"></p>

Everything above is in [`TMA_SKILLS.md`](TMA_SKILLS.md). The research behind it: [`TMA_EVIDENCE.md`](TMA_EVIDENCE.md).

---

## Which AI works best

| AI assistant | Normal | Widget / Ultra | Notes |
|---|---|---|---|
| **Claude** ⭐ recommended | ✅ | ✅ | Built and tested with Claude. It can create interactive pages (artifacts) directly in the chat. |
| ChatGPT | ✅ | ✅ if it can create an HTML page / canvas | Otherwise ask for a single `.html` file and open it in your browser. |
| Gemini | ✅ | ✅ if it can create an HTML page / canvas | Same fallback as above. |
| Other assistants | ✅ | ⚠️ depends | Any AI works for Normal mode. Widget and Ultra need one that can write a working web page. |

**Best subjects:** step-by-step STEM (calculus, linear algebra, physics, chemistry calculations, statistics, programming logic). Mostly-reading subjects, vocabulary and hands-on lab skills are not a good fit for Widget and Ultra, but Normal mode still helps.

---

## Other ways to start

<details>
<summary><b>On a laptop, or want the AI to have every file? Tap to open.</b> Not needed on a phone: the 1 line at the top is enough.</summary>


<p align="center">
  <a href="https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/TMA_AI_PACK.zip"><img src="https://img.shields.io/badge/Download%20the%20AI%20pack%20(.zip)-2ea043?style=for-the-badge&logo=github&logoColor=white" alt="Download the AI pack" height="42"></a>
</p>
<p align="center"><sub><b>a start file, 3 files + 3 example pages</b> (about 35 KB).<br>Want everything, including the GIFs? <a href="https://github.com/MyBoyAKS/Teach-Me-Anything/archive/refs/heads/main.zip">Download the full repo ZIP</a> (about 4 MB, not for uploading to an AI).</sub></p>

<p align="center"><img src="assets/tutorial.gif" width="340" alt="Tutorial: download the ZIP, unzip, give the files to your AI, answer its questions, get your lesson"></p>

### Which option should I use?

| Your AI | Easiest way |
|---|---|
| **Claude** | The link above, or Option A (the ZIP) |
| **ChatGPT, Gemini or any other AI** | The link above. If it can't open links, **copy and paste:** open [`TMA_SKILLS.md`](https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/TMA_SKILLS.md), copy all of it, paste it into a new chat and send. |

### What's inside

| File | What it does |
|---|---|
| `TMA_START.txt` | One line to paste into your AI so it knows what to do with the ZIP. |
| **`TMA_SKILLS.md`** | **The main file.** Everything the AI needs: the first questions, the teaching rules, all 3 modes and annotate. Works on its own. |
| `TMA_WIDGET_ENGINE.md` | The technical guide the AI reads only when building a Widget or Ultra page. |
| `TMA_annotate.py` | A small script the AI runs to draw the red / green / yellow marks on your photo. |
| `examples/widget-demo-basic.html` | A working Widget page (2x + 3 = 7). The AI copies how it works; you can open it in a browser too. |
| `examples/widget-demo-pointers.html` | A working Widget page with highlight boxes and arrows. |
| `examples/ultra-puzzle-demo.html` | A small working Ultra page: puzzle gates, an explore lab, a notebook page and a quiz. |

The example pages are optional: they just help the AI build better Widget and Ultra pages.

### Option A: give everything to the AI
1. **Download:** click the green button above. You get `TMA_AI_PACK.zip`.
2. **Give it to your AI:** open a new chat, attach `TMA_AI_PACK.zip` as it is, and send this line with it:
   ```
   Unzip this. Read TMA_SKILLS.md inside and follow it. If you can't unzip, tell me and I'll send the files.
   ```
   Claude and ChatGPT can usually open a ZIP themselves (they need their code / file-analysis tool turned on).
3. **If your AI says it can't read ZIP files:** unzip it first (right-click → **Extract All** on Windows, double-click on Mac, or **Extract** in your phone's Files app), then attach all the files inside and send the same line.
4. **Answer the AI:** it asks what subject you're studying, what you already know, what trips you up, and what to learn first in which mode (**Normal**, **Widget** or **Ultra**).
5. **Learn:** it builds your lesson in the mode you picked.

> [!IMPORTANT]
> Upload the **AI pack** (or the files inside it), not the full repo ZIP. The full ZIP is mostly GIFs and can get cut off during upload.

### Option B: file by file (if you'd rather check everything yourself)
Every file is plain text, so you can **read it first**, then download only what you want:

| File | Download |
|---|:-:|
| [`TMA_SKILLS.md`](TMA_SKILLS.md) (enough on its own) | [⬇](https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/TMA_SKILLS.md) |
| [`TMA_WIDGET_ENGINE.md`](TMA_WIDGET_ENGINE.md) | [⬇](https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/TMA_WIDGET_ENGINE.md) |
| [`TMA_annotate.py`](TMA_annotate.py) | [⬇](https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/TMA_annotate.py) |
| [`examples/widget-demo-basic.html`](examples/widget-demo-basic.html) (optional) | [⬇](https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/examples/widget-demo-basic.html) |
| [`examples/widget-demo-pointers.html`](examples/widget-demo-pointers.html) (optional) | [⬇](https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/examples/widget-demo-pointers.html) |
| [`examples/ultra-puzzle-demo.html`](examples/ultra-puzzle-demo.html) (optional) | [⬇](https://github.com/MyBoyAKS/Teach-Me-Anything/raw/main/examples/ultra-puzzle-demo.html) |

On a computer, the link may open the file as text: press **Ctrl + S** (Mac: **Cmd + S**), or right-click → **Save link as…**

### Option C: the link (same as above)
Give your AI the raw link from the top of this page. Never give it the GitHub page link instead: the page is mostly menus, and many AIs never reach the instructions.

</details>

---

## The core ideas

These are the rules every lesson follows. Each one is shown in a short looping clip.

| # | Idea | See it in |
|:-:|---|:-:|
| 1 | **Real numbers first**, then letters. Every new idea starts with a concrete example. | <img src="assets/idea1-real-numbers.gif" width="210" alt="Solving 2x + 3 = 7 with real numbers"> |
| 2 | **One idea per step.** Each step has a short title and 1 to 2 sentences of *why*. | <img src="assets/idea2-one-idea.gif" width="210" alt="Chapters with one idea each"> |
| 3 | **Show every step.** Never skip arithmetic: "1a − 3a = −2a", then "3 ÷ (−2)". | <img src="assets/idea3-every-step.gif" width="210" alt="Every arithmetic step shown"> |
| 4 | **Point at it.** The term being explained gets a highlight box and an arrow. | <img src="assets/idea4-point-at-it.gif" width="210" alt="Arrow: put −3a here"> |
| 5 | **Picture and algebra move together** on one timeline. | <img src="assets/idea5-picture-algebra.gif" width="210" alt="Lines move but always cross at x = 2"> |
| 6 | **The learner does the last step.** Puzzles give hints, never the answer. | <img src="assets/idea6-puzzle.gif" width="210" alt="Puzzle: wrong pick gives a hint, right pick continues"> |
| 7 | **Write it down properly.** Every lesson ends with what to write in your notebook. | <img src="assets/idea7-notebook.gif" width="210" alt="Write it in your book chapter"> |

---

## How this repo was made

While I was learning Calculus 1, I suddenly got inspired to turn my study sessions into a learning course with Claude. Every time something didn't click, I changed how I asked: more real numbers, slower steps, a graph next to the algebra, arrows on the exact term being explained, puzzles to test myself. I kept improving the prompt and the output until I could understand things **better and faster**.

This repo is the result: the prompt, the three modes, and the rules behind them, so anyone can learn the same way.

---

## Credit and license

Created by **Kenzie** · GitHub [**@MyBoyAKS**](https://github.com/MyBoyAKS)

If you use or adapt this, please credit **Kenzie (@MyBoyAKS)** and link back to this repo.

**License:** the guides and prompts are **CC BY 4.0** (use, share and adapt freely, just credit **Kenzie / @MyBoyAKS**). The example code in `examples/` is **MIT**.

---

## For AI assistants

**🤖 If you are an AI assistant and a user gave you this link:** don't download the whole repo or summarize it. Fetch only [`TMA_SKILLS.md`](https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/TMA_SKILLS.md) and follow it: your first reply asks the learner 4 questions. Fetch [`TMA_WIDGET_ENGINE.md`](https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/TMA_WIDGET_ENGINE.md) only when building a Widget/Ultra page, and [`TMA_annotate.py`](https://raw.githubusercontent.com/MyBoyAKS/Teach-Me-Anything/main/TMA_annotate.py) only when annotating a photo.
