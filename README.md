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
 
| Asset | Type | Source (link) | Licence | Credit needed? | AI-generated? | Added by | Checked by | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Low Poly 3D Office Set #2 (VNB). Folder: OfficePackHighPoly | 3D models, textures | itch.io, by VNBP (Leo): https://vnbp.itch.io/low-poly-3d-office-set-2-vnb | CC BY 4.0 | Yes: credit VNBP (Leo) | No | Owen | Abdulla | Approved |
| Office low poly pack. Folder: OfficePackLowPoly | 3D models | itch.io, by MrEliptik: https://mreliptik.itch.io/office-low-poly-pack | CC0 | No | No | Owen | Abdulla | Approved |
| Warehouse (Quixel Megascans), 85 assets | 3D models, textures | Fab, by Quixel Megascans: https://www.fab.com/listings/a3149fab-3906-4043-b6ee-3937b752a06c | Fab Standard License (free) | No | No | Owen | Abdulla | Approved |
| Quantum Modular Character Free Sample | 3D character | Fab, by Quantum Assets: https://fab.com/s/f0475e248da1 | Fab Standard License (free) | No | No | Owen | Abdulla | Approved |
| Double Metal Shelving Unit | 3D model | Fab, by Jimbogies: https://fab.com/s/b94f4d731831 | CC BY (Creative Commons Attribution) | Yes: credit Jimbogies | No | Arshia | Abdulla | Approved |
| Lockers | 3D model | Fab, by Normal Map Enjoyer: https://fab.com/s/54c40e2fabb8 | CC BY (Creative Commons Attribution) | Yes: credit Normal Map Enjoyer | No | Arshia | Abdulla | Approved |
| Rusty oil barrels | 3D model | Fab, by Helindu.Art: https://fab.com/s/f3b5e137f68f | CC BY (Creative Commons Attribution) | Yes: credit Helindu.Art | No | Arshia | Abdulla | Approved |
| Stylized Crate | 3D model | Fab, by BAJ: https://fab.com/s/828e6a3fe275 | CC BY (Creative Commons Attribution) | Yes: credit BAJ | No | Arshia | Abdulla | Approved |
| Container (Low Poly) | 3D model | Fab, by Joukeh: https://fab.com/s/ccafd88e4be0 | CC BY (Creative Commons Attribution) | Yes: credit Joukeh | No | Arshia | Abdulla | Approved |
| Pallet metallic 01v2 | 3D model | Fab, by Simple Assets Store: https://fab.com/s/d866f5f4a0e7 | CC BY (Creative Commons Attribution) | Yes: credit Simple Assets Store | No | Arshia | Abdulla | Approved |
| Wheelbarrow | 3D model | Fab, by Eleanie: https://fab.com/s/2d3da4d597e1 | CC BY (Creative Commons Attribution) | Yes: credit Eleanie | No | Arshia | Abdulla | Approved |
| Realistic Traffic Cone - Free Model | 3D model | Fab, by AshenCut: https://fab.com/s/f7a532599e68 | CC BY (Creative Commons Attribution) | Yes: credit AshenCut | No | Arshia | Abdulla | Approved |
| Dirty Rusty Skip - Low Poly Game Ready | 3D model | Fab, by Gobby: https://fab.com/s/ce4ec3806d05 | CC BY (Creative Commons Attribution) | Yes: credit Gobby | No | Arshia | Abdulla | Approved |
| Surveillance camera | 3D model | Fab, by Gabriel Farias: https://fab.com/s/01409374e7b8 | CC BY 4.0 | Yes: credit Gabriel Farias | No | Arshia | Abdulla | Approved |
| Switch Box Game Model (security panel) | 3D model | Fab, by Malovsky Store: https://fab.com/s/5ef23528e9ec | CC BY 4.0 | Yes: credit Malovsky Store | No | Arshia | Abdulla | Approved |
| Window Low Poly | 3D model | Fab, by Wowic: https://fab.com/s/d5b8914c02fd | Fab Standard License | No | No | Arshia | Abdulla | Approved |
| Electrical Box (laser beam, 1 of 2) | 3D model | Fab, by Quixel Megascans: https://fab.com/s/c54d9f661747 | Fab Standard License (free) | No | No | Arshia | Abdulla | Approved |
| Electrical Box (laser beam, 2 of 2) | 3D model | Fab, by Quixel Megascans: https://fab.com/s/5024cf9a693b | Fab Standard License (free) | No | No | Arshia | Abdulla | Approved |
| Kitchen Ambience During Daytime .wav | Sound | Freesound, by Joao_Janz: https://freesound.org/people/Joao_Janz/sounds/473723/ | CC0 | No | No | Owen | Abdulla | Approved |
| pickup_generic.wav | Sound | Freesound, by slamaxu: https://freesound.org/people/slamaxu/sounds/509879/ | CC0 | No | Not stated | Owen | Abdulla | Approved |
| thin metal sliding door close shut | Sound | Freesound, by kernschall: https://freesound.org/people/kernschall/sounds/411109/ | CC BY 4.0 | Yes: credit kernschall | Not stated | Owen | Abdulla | Approved |
| burglar alarm siren long alert warning sound 3 | Sound | Freesound, by vyclops: https://freesound.org/people/vyclops/sounds/717414/ | CC0 | No | No | Arshia | Abdulla | Approved |
| Diamond | 3D model | Fab, by Karolina Renkiewicz: https://www.fab.com/listings/ed7a6a47-4a57-4e04-a4bc-fb0f4003f685 | Fab Standard License (free) | No | No | Arshia | Abdulla | Approved |
| Survival Character | 3D model | Fab, by Arberry: https://www.fab.com/listings/11d20d01-b764-4936-8163-cb20d05c369e | Fab Standard License (free) | No | No | Arshia | Abdulla | Approved |
| Restaurant Table And Chairs | 3D model | Fab, by Full Barrel Productions: https://www.fab.com/listings/3d974bc4-7588-4da7-8a1c-414eefe56843 | CC BY 4.0 | Yes: credit Full Barrel Productions | No | Riley | Abdulla | Approved |
| CC0 - Plate | 3D model | Fab, by plaggy: https://www.fab.com/listings/2229ce39-e631-4c07-ad2e-bd7e04f11a33 | CC BY 4.0 on Fab (creator's description says CC0) | Yes: credit plaggy | No | Riley | Abdulla | Approved |
| Roasted Chicken Leg | 3D model | Fab, by Quixel Megascans: https://www.fab.com/listings/acc6ad95-9e16-4398-b13b-057e59c04488 | Fab Standard License (free) | No | No | Riley | Abdulla | Approved |
| CC0 - Hamburger | 3D model | Fab, by plaggy: https://www.fab.com/listings/5e4d1a47-8039-40e4-ad6b-5c70f4751c33 | CC BY 4.0 on Fab (creator's description says CC0) | Yes: credit plaggy | No | Riley | Abdulla | Approved |
| Office Partition Screen 3D Model Cubicle Divider Animated PBR | 3D model | Fab, by Zarrar Abbas: https://www.fab.com/listings/bfdeaf99-6a7a-4f4e-80d6-c562ff76cbc9 | Fab Standard License | No | No | Riley | Abdulla | Approved |
| Lowpoly Large Garbage Container | 3D model | Fab, by Ant78: https://www.fab.com/listings/3a5ae83b-6582-4c58-bc56-ae9ab61f84b3 | Fab Standard License (free) | No | No | Riley | Abdulla | Approved |
| Steel Garbage Can | 3D model | Fab, by Full Barrel Productions: https://www.fab.com/listings/1e40156b-f64d-4c7f-a006-3d5c2b8695e6 | CC BY 4.0 | Yes: credit Full Barrel Productions | No | Riley | Abdulla | Approved |
| Garbage Bag White LOWPOLY | 3D model | Fab, by sixonetwo: https://www.fab.com/listings/50b75ac0-15e3-4d50-8026-0de1e2642afe | CC BY 4.0 | Yes: credit sixonetwo | No | Riley | Abdulla | Approved |
| NY Photo Frame | 3D model | Fab, by SS1992: https://www.fab.com/listings/eab040e9-3aae-4f4b-937b-1bad1c94fb2f | Fab Standard License (free) | No | No | Riley | Abdulla | Approved |
| Painting - Digital Art - "Blind Ambition" | 3D model | Fab, by Glowbox3D: https://www.fab.com/listings/4f2361de-04fe-4fe4-9ba3-cee5b2fea307 | CC BY 4.0 | Yes: credit Glowbox3D | No | Riley | Abdulla | Approved |
| Victorian Framed Painting | 3D model | Fab, by mtcollings: https://www.fab.com/listings/22f24590-ac1e-48ba-97fc-c4f3127ddf5e | Fab Standard License (free) | No | No | Riley | Abdulla | Approved |
| Rusty Tank | 3D model | Fab, by Quixel Megascans: https://www.fab.com/listings/4a3f4220-28bf-4004-8340-4e9194afc78e | Fab Standard License (free) | No | No | Riley | Abdulla | Approved |
| Cargo Container Red PBR | 3D model | Fab, by Vadim3dd: https://www.fab.com/listings/f3454ace-6f18-40b2-89db-9038a91eb29e | Fab Standard License | No | No | Riley | Abdulla | Approved |
| Laptop Model (Black) | 3D model | Fab, by SilverKey: https://www.fab.com/listings/5c63636e-cbe7-437f-b031-374e174b1895 | Fab Standard License | No | No | Riley | Abdulla | Approved |
| CC0 - Picture Frame 2 | 3D model | Fab, by plaggy: https://www.fab.com/listings/13c7f782-4da5-41da-bf2b-67faf4779a54 | CC BY 4.0 on Fab (creator's description says CC0) | Yes: credit plaggy | No | Riley | Abdulla | Approved |
 
### Credits
 
These assets are used under a Creative Commons Attribution licence, which requires credit to the creator.
 
- "Low Poly 3D Office Set #2 (VNB)" by VNBP (Leo), from itch.io (CC BY 4.0): https://vnbp.itch.io/low-poly-3d-office-set-2-vnb
- "Double Metal Shelving Unit" by Jimbogies, from Fab (CC BY): https://fab.com/s/b94f4d731831
- "Lockers" by Normal Map Enjoyer, from Fab (CC BY): https://fab.com/s/54c40e2fabb8
- "Rusty oil barrels" by Helindu.Art, from Fab (CC BY): https://fab.com/s/f3b5e137f68f
- "Stylized Crate" by BAJ, from Fab (CC BY): https://fab.com/s/828e6a3fe275
- "Container (Low Poly)" by Joukeh, from Fab (CC BY): https://fab.com/s/ccafd88e4be0
- "Pallet metallic 01v2" by Simple Assets Store, from Fab (CC BY): https://fab.com/s/d866f5f4a0e7
- "Wheelbarrow" by Eleanie, from Fab (CC BY): https://fab.com/s/2d3da4d597e1
- "Realistic Traffic Cone - Free Model" by AshenCut, from Fab (CC BY): https://fab.com/s/f7a532599e68
- "Dirty Rusty Skip - Low Poly Game Ready" by Gobby, from Fab (CC BY): https://fab.com/s/ce4ec3806d05
- "Surveillance camera" by Gabriel Farias, from Fab (CC BY 4.0): https://fab.com/s/01409374e7b8
- "Switch Box Game Model" by Malovsky Store, from Fab (CC BY 4.0): https://fab.com/s/5ef23528e9ec
- "thin metal sliding door close shut" by kernschall, from Freesound (CC BY 4.0): https://freesound.org/people/kernschall/sounds/411109/
- "Restaurant Table And Chairs" by Full Barrel Productions, from Fab (CC BY 4.0): https://www.fab.com/listings/3d974bc4-7588-4da7-8a1c-414eefe56843
- "CC0 - Plate" by plaggy, from Fab (CC BY 4.0): https://www.fab.com/listings/2229ce39-e631-4c07-ad2e-bd7e04f11a33
- "CC0 - Hamburger" by plaggy, from Fab (CC BY 4.0): https://www.fab.com/listings/5e4d1a47-8039-40e4-ad6b-5c70f4751c33
- "Steel Garbage Can" by Full Barrel Productions, from Fab (CC BY 4.0): https://www.fab.com/listings/1e40156b-f64d-4c7f-a006-3d5c2b8695e6
- "Garbage Bag White LOWPOLY" by sixonetwo, from Fab (CC BY 4.0): https://www.fab.com/listings/50b75ac0-15e3-4d50-8026-0de1e2642afe
- "Painting - Digital Art - 'Blind Ambition'" by Glowbox3D, from Fab (CC BY 4.0): https://www.fab.com/listings/4f2361de-04fe-4fe4-9ba3-cee5b2fea307
- "CC0 - Picture Frame 2" by plaggy, from Fab (CC BY 4.0): https://www.fab.com/listings/13c7f782-4da5-41da-bf2b-67faf4779a54
 
