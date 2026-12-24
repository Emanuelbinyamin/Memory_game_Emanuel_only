<div align="center">

# 🧠 Memory_game_Emanuel_only

### Simpsons-Themed Blazor Server Memory Match · Full `V1 → V4` Evolution

![.NET 7](https://img.shields.io/badge/.NET-7.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Blazor Server](https://img.shields.io/badge/Blazor-Server-89C4E1?style=for-the-badge&logo=blazor&logoColor=black)
![C#](https://img.shields.io/badge/Language-C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Evolution](https://img.shields.io/badge/Iterations-V1_%E2%86%92_V2_%E2%86%92_V3_%E2%86%92_V4-FFD90F?style=for-the-badge&logoColor=black)
![Difficulty](https://img.shields.io/badge/Levels-6_%C2%B7_8_%C2%B7_12_Cards-4CAF50?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/NuGet_Packages-0-808080?style=for-the-badge)

**Zero database. Zero external packages. A classic card-matching game that uniquely preserves every single learning iteration side by side — from 8 hardcoded variables in `V1` to shuffled arrays, closure-safe loops, and multi-level play in `V4`.**

</div>

---

## 🎨 Visual Theme & Board Layout

![Footer Sky Blue](https://img.shields.io/badge/Footer-%2389C4E1-89C4E1?style=flat-square)
![Action Green](https://img.shields.io/badge/Level_Buttons-%234CAF50-4CAF50?style=flat-square)
![Modal Card](https://img.shields.io/badge/Replay_Card-%23F2F2F2-F2F2F2?style=flat-square)
![Hover Black](https://img.shields.io/badge/Button_Hover-%23000000-000000?style=flat-square)
![Text White](https://img.shields.io/badge/Header_%26_Border-%23FFFFFF-FFFFFF?style=flat-square)

```text
+-----------------------------------------------------------------------+
|          How are you Gonne solve it right now? 🤔 0 / 0               |
|-----------------------------------------------------------------------|
|                                                                       |
|     +-----------+  +-----------+  +-----------+  +-----------+        |
|     |   BACK    |  |  SIMPSON  |  |   BACK    |  |   BACK    |        |
|     |  200x200  |  |  #1..#6   |  |  200x200  |  |  200x200  |        |
|     +-----------+  +-----------+  +-----------+  +-----------+        |
|                                                                       |
|     +-----------+  +-----------+  +-----------+  +-----------+        |
|     |   BACK    |  |   BACK    |  |  SIMPSON  |  |   BACK    |        |
|     |  200x200  |  |  200x200  |  |  #1..#6   |  |  200x200  |        |
|     +-----------+  +-----------+  +-----------+  +-----------+        |
|      (12 cards on / & /V4extreme · 8 on /V4hard · 6 on /V4eazy)       |
|                                                                       |
|  End Screen:  Winner / Losserrr!  ->  [Easy]  [Hard]  [Exterme!]      |
|-----------------------------------------------------------------------|
|  Sympsons Cards!                                                      |
+-----------------------------------------------------------------------+
```

---

## 🧬 The Evolution Museum (`V1` → `V2` → `V3` → `V4`)

Every milestone remains live and routable inside `Pages/`, turning the repository into a step-by-step refactoring timeline:

```mermaid
flowchart LR
    V1["/V1 · V1.razor<br/>8 fields & 8 handlers<br/>Manual flip toggle"] --> V2["/V2 · V2.razor<br/>switch(k) + isFirst<br/>1000 ms auto flip-back"]
    V2 --> V3["/V3 · V3.razor<br/>pics[] & src[] arrays<br/>Real pair matching"]
    V3 --> V4["/ · /V4eazy · /V4hard · /V4extreme<br/>@for loop + Random swap shuffle<br/>700 ms delay + Flip limit"]
```

| Route | Component | Cards (Pairs) | Shuffled? | Match Check? | Max Flips | Key Programming Milestone |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `/V1` | `Pages/V1.razor` | `8` (`4`) | ❌ | ❌ | ∞ | Separate `src1`–`src8` / `pic1`–`pic8` fields and 8 individual `PicN_Click()` handlers; pairs sit directly above each other (`1↔5`, `2↔6`, `3↔7`, `4↔8`). |
| `/V2` | `Pages/V2.razor` | `8` (`4`) | ❌ | ❌ | ∞ | Unified `Pic_Click(int k)` with `switch (k)`, `isFirst` turn flag, `prevCard`, and `1000 ms` `Task.Run` flip-back (always flips both back). |
| `/V3` | `Pages/V3.razor` | `8` (`4`) | ❌ | ✅ | ∞ | Refactored into `pics[]` & `src[]` arrays with `SetSrcs()` / `SetPics()`, face-up click guard (`src[k] == back`), and match checking that leaves pairs open. |
| **`/`** | **`Pages/cards_memory_game.razor`** | **`12` (`6`)** | **✅** | **✅** | **`24`** | **Dynamic `@for` rendering with closure copy (`int k = i`), `Swap` shuffle, `700 ms` delay, flip budget (`2 × cards`), and `Winner` / `Losserrr!` end screen.** |
| `/V4eazy` | `Pages/V4easy.razor` | `6` (`3`) | ✅ | ✅ | `12` | Easy mode (`sympson1big`–`sympson3big`). |
| `/V4hard` | `Pages/V4hard.razor` | `8` (`4`) | ✅ | ✅ | `16` | Hard mode (`sympson1big`–`sympson4big`). |
| `/V4extreme` | `Pages/V4extreme.razor` | `12` (`6`) | ✅ | ✅ | `24` | Extreme mode (`sympson1big`–`sympson6big`). |

---

## ⚙️ Core Mechanics in the Final Build

| Mechanic | How It Works (`cards_memory_game.razor` & `V4*.razor`) |
| :--- | :--- |
| **🔀 Board Shuffle** | `SetPics()` fills matching pairs and loops `i = 0 .. pics.Length - 1`, calling `Swap(i, rnd.Next(pics.Length))` on initialization. |
| **🧲 Safe Loop Closure** | Captures `int k = i;` inside the `@for` loop before wiring `@onclick="(() => Pic_Click(k))"` so every card passes its own index instead of the final loop value (`pics.Length`). |
| **🛡️ Face-Up Click Guard** | `Pic_Click(int k)` only reacts when `src[k] == back`, preventing double-clicking an already revealed card. |
| **⏱️ Turn Reveal & Check** | On every second card (`!isFirst`), `Task.Run(() => Flip(prevCard, k))` waits **`700 ms`** (`Thread.Sleep(700)`), flips mismatches back to `images/backpic1.jpg`, increments `countDualRightCard` on matches, and refreshes the UI via `await InvokeAsync(StateHasChanged)`. |
| **🏆 Win / Loss Rules** | `alloptoin = 2 * pics.Length`. Reaching `countDualRightCard == src.Length / 2` triggers **`Winner`**; reaching `countCard >= alloptoin` without all pairs (after an extra `100 ms` delay) triggers **`Losserrr!`**. Both swap the grid for the level-selector card (`Easy` / `Hard` / `Exterme!`). |

---

## 🚀 Run Locally

Requires only the **.NET 7.0 SDK** — no database or external packages needed.

```bash
git clone [https://github.com/Emanuelbinyamin/Memory_game_Emanuel_only.git](https://github.com/Emanuelbinyamin/Memory_game_Emanuel_only.git)
cd Memory_game_Emanuel_only
dotnet run --project "Memory_game_Emanuel_only..csproj"
```

> [!NOTE]
> Notice the **double dot** in **`Memory_game_Emanuel_only..csproj`** (and `.sln`) — keep both dots when running from the CLI.

Open the printed local URL in your browser:
* Final 12-card game: `/`
* Difficulty variants: `/V4eazy` · `/V4hard` · `/V4extreme`
* Evolution history: `/V1` · `/V2` · `/V3`

---

## 📂 Project Structure

```text
Memory_game_Emanuel_only/
├── Program.cs                           # Blazor Server host & routing setup
├── App.razor                            # Router + NotFound fallback
├── MainLayout.razor                     # Minimal <main> @Body wrapper
├── _Imports.razor                       # Shared Razor imports
├── Memory_game_Emanuel_only..csproj     # Target: net7.0 (note double dot)
├── Memory_game_Emanuel_only..sln        # Visual Studio solution (note double dot)
├── Pages/
│   ├── _Host.cshtml                     # Shell, CSS links & blazor.server.js
│   ├── cards_memory_game.razor          # Main 12-card game (route: /)
│   ├── V1.razor                         # Iteration 1: 8 fields & 8 handlers (/V1)
│   ├── V2.razor                         # Iteration 2: switch + 1s flip-back (/V2)
│   ├── V3.razor                         # Iteration 3: arrays + match check (/V3)
│   ├── V4easy.razor                     # 6-card Easy mode (/V4eazy)
│   ├── V4hard.razor                     # 8-card Hard mode (/V4hard)
│   └── V4extreme.razor                  # 12-card Extreme mode (/V4extreme)
└── wwwroot/
    ├── css/
    │   ├── Galery_memory_game.css       # Board grid, buttons & end-screen styles
    │   └── site.css                     # Default Blazor error UI
    └── images/
        ├── backpic1.jpg                 # Active card-back image
        ├── background1.jpg              # Page background image
        ├── sympson1big.jpg .. 6big.jpg  # 6 Simpsons pair faces (V1/V2 use 1,2,4,5)
        ├── background2.jpg, 3.jpg       # Unused extra backgrounds
        └── backpic.jpg                  # Unused alternate card back
```

---

<details>
<summary><b>🛠️ Technical Notes & Known Quirks</b></summary>

> [!WARNING]
> **Stylesheet Link Mismatch (`Pages/_Host.cshtml`, line 12):** `_Host.cshtml` requests `<link href="css/Galery.css" rel="stylesheet" />`, whereas the actual stylesheet on disk is **`wwwroot/css/Galery_memory_game.css`**. Because of that mismatch, the board loads unstyled (and `.header2` / `.divtoinfotmationpage3` remain visible before the game ends). To fix it locally, change line 12 of `Pages/_Host.cshtml` to `css/Galery_memory_game.css` (or rename the CSS file to `Galery.css`).

> [!NOTE]
> * **Initial `0 / 0` counter:** `alloptoin` is calculated inside `Pic_Click` instead of `OnInitialized`, so the header reads `0 / 0` until your first card flip (after which it updates to `1 / 24`, `1 / 16`, or `1 / 12`).
> * **Route & label spellings:** `Pages/V4easy.razor` binds to **`/V4eazy`** (with a `z`), and `Pages/V4extreme.razor`'s `Exterme!` replay button navigates back to **`/`** (which also runs the 12-card game).
> * **Threading & rapid clicks:** `Flip` runs inside `Task.Run` with `async void` and `Thread.Sleep(700)` without locking input during the `700 ms` reveal window, so clicking a third card quickly before the previous pair flips back can overlap turn state. A modern Blazor refactor would swap `Thread.Sleep` for `await Task.Delay(700)` and add an `isBusy` guard.
> * **Shuffle algorithm:** `Swap(i, rnd.Next(pics.Length))` produces a valid permutation for casual play (classic Fisher–Yates uses `rnd.Next(i, pics.Length)` for uniform probabilities).
> * **Carried-over artifacts:** Visibility toggle classes `.NOPClicked`, `.NOPClickeAboutme`, and `.NOPClickeAboutme2` are reused from the companion multi-page school site. `@inject IJSRuntime JSRuntime` (on `/` and `/V4*`), `.divtoinfotmationpage2` / `.thelinktoinformationpage2` in CSS, and `background2.jpg`, `background3.jpg`, `backpic.jpg` in `wwwroot/images/` are unused.

</details>

---

<div align="center">

<sub>Solution: `Memory_game_Emanuel_only..sln` · Namespace: `Memory_game_Emanuel_only_` · Target: `net7.0`</sub>

</div>
