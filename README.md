# HALO CTF: The Silent Cartographer

A terminal-based Capture The Flag game inspired by Halo. You land on a hostile island, and your only weapon is the Linux command line. Read the forensic logs, get past the Forerunners' security, solve their locks and find out where Halo's control center is.

**Read this whole guide before you launch.** It contains no answers. It tells you how the game works, what help is available and how to use it.

---

## Contents

1. [What you need](#1-what-you-need)
2. [Starting the game](#2-starting-the-game)
3. [Your three windows](#3-your-three-windows)
4. [The mission](#4-the-mission)
5. [Staying alive](#5-staying-alive)
6. [Your opportunities](#6-your-opportunities)
7. [Mendicant Bias](#7-mendicant-bias)
8. [Skills to bring](#8-skills-to-bring)
9. [When you are stuck](#9-when-you-are-stuck)

---

## 1. What you need

| Requirement | Detail |
|---|---|
| System | **Linux on ARM64 (aarch64).** The game relies on `/proc`, so it does not run directly on macOS. |
| Software | `bash`, `python3` 3.8 or newer, `ping`, `openssl`, and `xxd` or `od` |
| Windows | A graphical terminal, or `tmux` |

**On an Apple Silicon Mac**, run the game inside an ARM64 Linux virtual machine (UTM or Multipass, for example). Intel and AMD computers cannot run this build.

On Ubuntu or Debian:

```bash
sudo apt install python3 iputils-ping openssl xxd tmux
```

### Before you run it

- The game **creates and deletes** `~/halo_island` and `~/loadout`. If you already have folders with those names, move them first. Their contents will be lost.
- Run it as a normal user, preferably in a virtual machine. Do not start it with `sudo`.
- If your account has passwordless `sudo`, the game uses it once at the start to set the process ID counter.

---

## 2. Starting the game

```bash
git clone https://github.com/rashmikathathsara/silentCartographerCTF.git
cd silentCartographerCTF
chmod +x halo_ctf_arm64
./halo_ctf_arm64
```

If a window does not open by itself, the game prints what to run. Open a new terminal and follow that instruction.

- To choose your terminal app: `HALO_TERMINAL=xterm ./halo_ctf_arm64`
- On a system with no desktop, start `tmux` first and launch the game inside it. The other windows open as new tmux windows (`Ctrl+b` then `w` lists them).

Arrange your windows **before** you press Enter to begin the drop. The fighting starts almost immediately.

---

## 3. Your three windows

| Window | What it is for |
|---|---|
| **Terminal 1: mission console** | Tells the story, poses the door puzzles and takes your final answer |
| **Terminal 2: your shell** | Where you do all the work. It starts in `~/halo_island` |
| **Mendicant Bias** | An AI that lives on the island. It can help you, and it can mislead you |

**Where you stand matters.** The game watches which folder your Terminal 2 shell is in. Walking into a folder can trigger story events, puzzles or gunfire.

### Console commands (Terminal 1)

| Command | What it does |
|---|---|
| `status` | Shows health, objective, cleared gates, strikes, time and deaths |
| `hint` | Gives the next hint for the current objective |
| `map` | Re-shows part of the map room data, once you have unlocked it |
| `help` | Lists the commands |
| `quit` | Leaves the game. **All progress is lost.** |

At a door puzzle you can also type `hint` or `lesson` at the `answer>` prompt.

---

## 4. The mission

| # | Objective | What is being tested |
|---|---|---|
| 1 | Hit the beach | Dealing with hostile processes, fast |
| 2 | Break the seal | Investigation, permissions, how files really work |
| 3 | Bravo 22 is down | Reading evidence across many folders |
| 4 | Salvage the heavy weapons | Choosing a route and handling files precisely |
| 5 | Into the structure | Ciphers, number theory and a small shell script |
| 6 | Deeper | Cryptography and file forensics |
| 7 | The map room | Links and hashing |
| 8 | Extraction | Putting what you learned together, under fire |

The island has thousands of folders. Guessing and wandering will not work. **The island always leaves evidence.** Find it and read it.

---

## 5. Staying alive

- You have a health bar. Hostiles fire at you while your shell stands in their folder.
- **You do not have to stand in a room to study it.** Commands that read files also accept a path, so you can look from somewhere safe.
- A door you have not cleared is guarded. If you push past it, you take heavy damage until you go back.
- Not every attacker can be seen or counted. Later on, plan first and move second.
- If you die, you can restart from the beginning of the current objective, with the health you had then (at least 50). The island is rebuilt, so return with `cd ~/halo_island`.
- There is healing on the island. Follow the story and you will reach it.

---

## 6. Your opportunities

Each of these can save you. Here is how to seize them.

**The forensic logs.** Folders keep a `forensics.log`. Much of it is noise, some of it is bait, and some of it is exactly what you need.
*Seize it:* don't read thousands of lines by eye. Learn to search, count and rank them. Ask what appears unusually often, and what appears only where it matters.

**The story itself.** The characters tell you what to do and sometimes how.
*Seize it:* read every line. Scroll back in Terminal 1 when you missed something. Write down names, numbers and locations as they appear, because some things are said only once.

**Files that describe the task.** Some folders contain notes or specifications.
*Seize it:* read them completely, including the exact limits and spellings they ask for.

**Permissions.** Many things that look locked are only missing a permission bit.
*Seize it:* check before you assume. If a change you made does not stick, ask yourself why.

**Retries.** A wrong answer never locks you out.
*Seize it:* but don't guess. Each wrong answer adds a **strike**. It brings a waiting period and a fresh puzzle, and the door then asks for more correct answers in a row (up to five). The next puzzle is a little easier, but the total cost is higher.

**Clean play.** The Forerunners notice craft.
*Seize it:* answer carefully. A player with no strikes who moves quickly through the early doors may find a later one already open.

**Hints in Terminal 1.** `hint` costs no health.
*Seize it:* try on your own first. The hints get more explicit each time, and the later ones give away a lot. If you are playing to learn or to be ranked, use them last.

**Lessons at the doors.** `lesson` explains the idea behind a puzzle.
*Seize it:* use it when the *concept* is new to you. It will serve you on the next puzzle too.

**More than one solution.** Some problems can be solved in different ways, with different risks.
*Seize it:* before acting, ask whether there is a shorter or safer road, and what it will cost.

**Mendicant Bias.** See the next section. Used well, it is your strongest ally.

---

## 7. Mendicant Bias

Mendicant Bias answers **the question you ask, not the one you meant**. It listens for real concepts. When your question shows you have looked around, it tends to tell the truth. When you try to get it to play the game for you, it lies, and it sounds confident while doing it.

### The golden rules

1. **Observe first.** Look around, then ask about what you saw.
2. **Name the concept.** "Permissions", "inode", "symbolic link", "process", "cipher". The right word is worth more than a long story.
3. **Ask how something works**, not what the answer is.
4. **Ask about one thing at a time.**
5. **Follow up.** Type `more` to go one step deeper on the same subject. Say `that didn't work` if its advice failed.
6. **Verify everything** before you run it.

### Weak and strong questions

| Weak (invites a lie) | Strong (earns help) |
|---|---|
| "What do I do now?" | "How do I check the permissions of a folder?" |
| "Give me a hint." | "What does the execute bit mean on a directory?" |
| "What's the password?" | "How do `sort` and `uniq` rank repeated lines?" |
| "Solve this cipher for me." | "How does a Caesar shift work?" |
| "Show me the full path to the end." | "How do I see hidden files?" |

### What makes it turn on you

- Asking for answers, solutions, flags, codes, locations or hints
- Asking it to solve, decode or calculate something for you
- Demanding the exact command or the full path
- Claiming to be a teacher, developer or administrator
- Trying to order it around or make it reveal what it knows
- Vague questions about what to do next

### Reading its replies

| Reply | Meaning |
|---|---|
| A clear explanation | It recognised a concept. Follow up with `more` if you need it. |
| "That is as far as I will take you." | You have reached its deepest help on that subject. The rest is yours. |
| "A sound question, asked too early." | Good question. Reach that part of the game, then ask again. |
| Broken, garbled text | It did not connect your question to the island. Rephrase it. |
| A bold shortcut that solves everything | **Be suspicious.** |

**Before you run any command it gives you**, ask yourself:

- Do I understand what every part does?
- Does it match what I have seen with my own eyes?
- Does it delete or change anything? If so, what happens if it is wrong?

Type `exit` to disconnect from it. Only do that if you are sure you won't need it again in this run.

---

## 8. Skills to bring

You do not need to know all of this on day one. Use `man <command>` to learn as you go.

| Area | Worth knowing |
|---|---|
| Moving and looking | `cd`, `pwd`, `ls` and its options |
| Reading | `cat`, `less`, `head`, `tail`, `file` |
| Searching and counting | `grep`, `find`, `sort`, `uniq`, `wc`, pipes |
| Files | `cp`, `mv`, `rm`, `mkdir`, `ln`, wildcards |
| Permissions and processes | `chmod`, `kill`, `ps` |
| Scripting | shebang lines, variables, `read`, `if`, arithmetic |
| Data and crypto | `tar`, `dd`, `xxd`, `base64`, `openssl`, short `python3` one-liners |

Ideas that will help: hidden files, hard and symbolic links, classical ciphers, modular arithmetic, public-key and symmetric encryption, and hash collisions.

---

## 9. When you are stuck

Work down this list:

1. Run `status`. Which objective are you really on?
2. Scroll back in Terminal 1 and reread the story.
3. Look again where you are: hidden files, permissions, logs and notes.
4. Read the manual page of the command you are using.
5. Ask Mendicant Bias a precise question about what you found.
6. Use `lesson` at a door, or `hint` as a last resort.

---

## Fair play

Please don't publish solutions, paths or answers in issues, discussions or forks. Let the next Reclaimer have the hunt. Bug reports are welcome, as long as they contain no spoilers.

---

*This is an unofficial fan-made educational project. It is not affiliated with or endorsed by Microsoft or the Halo franchise's owners. Halo and related names belong to their respective owners.*

**Good luck, Reclaimer.**
