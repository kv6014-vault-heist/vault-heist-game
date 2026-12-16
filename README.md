# Blind Spot

Single-player third-person vault heist game. The thief breaks into a vault, opens containers, grabs the loot and escapes to the extraction point while avoiding AI guards, CCTV cameras and laser tripwires.

KV6014 Computing Group Project, Group DH5, Northumbria University.

Built in **Unreal Engine 5.7**.

---

## Team

| Name | Role |
|---|---|
| Arshia Masouleh | Team lead, project manager, backup developer |
| George Hepworth | Developer — thief character, detection, interaction, laser, alarm, menus |
| Owen Wilby | Developer — guard AI, pickups, point system, extraction, vault door |
| Nathan Oxley | Lead designer |
| Rui (Riley) Caig | Designer, backup developer |
| Abdulla Al-Nahdi | Cyber consultant, QA |

---

## What is in the game

**Thief**
Third-person character with an interaction sphere. Press **E** to interact with whatever is nearby. Carries a running points total from collected loot.

**Pickups**
Loot actors (pottery, figurines, pouches, keys, a diamond) with rarity outlines and a floating "press E" prompt. Each adds its own point value to the thief and plays a pickup sound.

**Interactable box**
A container with an animated lid. Opening it reveals the item stored inside, which can then be collected.

**Security cameras**
Detect the thief inside a cone of vision, report that the thief has been spotted and raise the alarm.

**Laser tripwires**
Trigger the shared alarm when crossed.

**Alarm**
Shared alarm system with a visible indicator and a siren.

**Disable panel**
Lets the thief switch off a linked camera and laser.

**Guards**
AI guards using a behaviour tree — random roaming, chase and attack. Four hits on the thief brings up the caught screen.

**Extraction**
The thief must reach the extraction point to bank the loot and finish the level.

**Menus**
Main menu, pause menu (Escape to pause and resume), credits screen, and settings including FOV, graphics quality, FPS limit, subtitle preference, colour vision options and interact-key rebinding.

> Detection and alarm feedback is currently on-screen debug text. HUD work is in progress.

> Note: the pause menu requires `BP_George_Thief` to be present in the level.

---

## Setup

You need **Unreal Engine 5.7** (also available in lab CIS 102) and **Git for Windows**, which includes Git LFS.

First time only:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git lfs install
cd ~/Documents
git clone https://github.com/kv6014-vault-heist/vault-heist-game.git
```

Then open `VaultHeist.uproject`. The first launch is slow while shaders compile — this is normal and can take several minutes.

**Levels:**
- Main menu: `Content/LevelPrototyping/Levels/MainMenuLevel`
- Playable level: `Content/LevelPrototyping/Levels/MainLevel`

---

## How to play

| Input | Action |
|---|---|
| W A S D | Move |
| Mouse | Look |
| Shift | Sprint |
| C | Crouch |
| E | Interact / pick up / open |
| Escape | Pause menu |

Goal: collect loot, avoid the guards, cameras and lasers, then reach the extraction point.

> Test the pause menu in **Standalone Game**, not Play-in-Editor — the editor intercepts the Escape key.

---

## Branches

| Branch | Contents |
|---|---|
| `main` | Integrated project — this is the one to play and demo |
| `owen` | Guard AI, pickups, extraction |
| `george-test-branch` | Thief, detection, laser, alarm, menus |
| `riley` | Design work |
| `Arshia` | Level blockout |

Work is merged into `main` by the team lead. Do not merge into `main` yourself.

To get someone's work:

```bash
git pull
git switch <branch>
git lfs pull
```

---

## Daily routine

**Close Unreal before pulling or switching branches.** Unreal holds files open and the operation will fail.

```bash
git pull
```

Lock a level or Blueprint before editing it, because Unreal files cannot be merged:

```bash
git lfs lock "path/to/file.umap"
```

When you finish:

```bash
git add .
git commit -m "what you did"
git push
git lfs unlock "path/to/file.umap"
```

Then add a line to the dev diary.

---

## Rules

- Work in your own folder (`Content/Developers/<yourname>/`) and your own test map
- Never edit a file someone else has locked — message them instead
- Small, frequent commits beat one big push at the end of the week
- Commit from your own GitHub account, it is the record of who did what
- Never commit tokens or passwords

---

## If something breaks

**"Repository not found" when cloning** — you are not signed in. Create a token on GitHub under Settings → Developer settings → Personal access tokens → Tokens (classic), tick `repo`, and use it as your password.

**Push rejected** — someone pushed first. Run `git pull`, then `git push`.

**"Unlink of file failed" during checkout or pull** — Unreal is still open. Close it and try again.

**Textures or levels look broken** — run `git lfs pull`.

**Push fails on a locked file** — run `git lfs unlock "path/to/file"`.

**Pasting into Git Bash adds strange characters** — type the command out, or paste with Shift + Insert.

**Editor is very slow to open** — it is rebuilding shaders and the derived data cache after Blueprint changes. Let it finish; close other heavy applications first.

---

## Assets

All assets must be free and licensed for our use. Add anything new to the table below and tell Abdulla.

| Asset | Creator | Licence |
|---|---|---|
| Wooden Door (door and door frame meshes) | kellett66, via Fab | CC BY 4.0 |
| Burglar alarm siren | vyclops, via Freesound (`717414`) | CC0 |

> The full approved asset list, including the Fab prop kits, Megascans scans and the Survival Character, is maintained separately — ask Abdulla.
