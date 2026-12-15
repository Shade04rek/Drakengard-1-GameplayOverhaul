# Drakengard Overhaul – Version 6

Game: Drakengard (NTSC-U)

File: SLUS-20732_9679D44C.pnach

Copy the .pnach file into PCSX2\cheats\ or PCSX2\patches\.


PCSXS2 cheat that overhauls menus, UI, combat, camera, movement, and controls.

# Features

Hard difficulty setting
DoD2 uppercut attack
Caim DoD2 berserk mode
Minor enemy juggle physics
New ally abilities
Sprint
Auto-attack
R3 lock-on
Ground and aerial Angelus rework
Air dash, double-jump, and slash-jump chains
Block projectiles, block counter attack
Faster animations
Quick menu, 360 camera, widescreen HUD , FOV
Farther render distance on aerial stages
Increased enemy spawn radius and aggro distance



# Controls/Mapping

................................
Ground Stage - Caim
................................
Cross: Jump, Double Jump (don't attempt to jump oob, for combat only)
L2+Cross: Special jump (high jump for aerial combos)
Triangle: Weapon Select
Square: Dodge Left (hold any direction to dodge any direction. only neutral dodges left)
Circle: Dodge Right (hold any direction to dodge any direction. only neutral dodges right)
L1: spell
L2: Block (can counterattack with R1 and R2 after blocking non-projectile attack), hold while attacking for manual-held enemy tareting
L3: Sprint (over 5 seconds of sprinting, speed increases to max speed. Additional L3 presses during sprint activates temporary sprint-bursts)
R1: Uppercut, Jump vertical-chop, Double jump heavy vertical-chop, Buffer on ground for ground vertical-chop (Hold while landing to chain to uppercut)
R2: Attack (hold to automatically perform attack combo), Jump slice chain
R3: Enemy lock-on toggle
Start: Pause
Select: Map/Status
D-Up: Summon Angelus
D-Down: Toggle Enemy HP Bar
D-Right: Summon Ally
D-Left: Caim Berserk mode

While in Berserk: Stickdown+L2+cross: Caim's DoD2 Boss spell

................................
Ground Stage - Angelus
................................

..........FAST-MODE.............
Right-stick-down during Fast-flight Mode: Bombing camera
Cross: Lock-height while held
Triangle: Turn-Around
Square: Dodge Left
Circle: Dodge Right
L1: Spell
L2: Boost
L3: Drift
R1: N/A
R2: Attack
R3: Toggle Flight Mode
Start: Pause
Select: Map/Status
D-Up: Unmount Angelus
D-Down: Toggle Enemy HP Bar

..........FREE-MODE.............
Left Stick: Move Forward/Back/Left/Right
Right Stick: Aim/Steer
Cross: Brake
Triangle: Turn-Around
Square: Dodge Left
Circle: Dodge Right
L1: Lift
L2: Boost
L3: Dodge Left/Right
R1: Spell
R2: Attack
R3: Toggle Flight Mode
Start: Pause
Select: Map/Status
D-Up: Unmount Angelus
D-Down: Toggle Enemy HP Bar

................................
Aerial Stage - Angelus
................................
Cross: Auto-aim targeted enemy, but only while held during "Drift".
Triangle: Turn Around
Square: Dodge Left
Circle: Dodge Right
L1: N/A
L2: Boost
L3: Drift (extended drift happens automatically after drift ends, *see notes below* )
R1: Spell
R2: Attack
R3: Target Enemy
Start: Pause
Select: Map/Status
D-Up: toggle movement mode
D-Down: Toggle Enemy HP Bar



................................
Aerial Stage - Angelus
................................

Cross: Auto-aim targeted enemy, but only while held during "Drift".

Triangle: Turn Around
Square: Dodge Left 
Circle: Dodge Right
L1: N/A
L2: Boost
L3: Drift
R1: Spell
R2: Attack
R3: Target Enemy
Start: Pause
Select: Map/Status
D-Left: Toggle Enemy HP Bar


### Notes

---Control Mapping: These are default controls since some mappings cannot be tied to in-game mapping system, such as d-pad buttons, though some face buttons and R1,R2,L1,L2 may be safely remapped. The safest way to remap though is controls setting in PCSX2.

---Ground Stage Angelus: Can not be dismounted from Angelus if above 50% health. Below 50% gives a 25% chance to be dismounted by any projectile. Below 25% gives a 50% chance to be dismounted.

---Aerial Stage Angelus & Extended Drift: Pressing L3 will cause Angelus to drift in her original trajectory while being able to turn and aim. In vanilla, the drift will end after a short time, but here instead of ending the drift will automatically enter a second stage. In this stage she will naturally glide and descend, while keeping trajectory of the first drift. Pressing L3 during the first drift will make her enter the 2nd stage on command. pressing L1 will make her ascend instead, and when letting go of L1 she will glide/descend again. These extended drift actions are exited by L2 boosting out of it, or dodging. The stage can be avoided entirely by boosting during the first drift. The extended drift trajectory is set depending on how far Angelus is turned when the first drift ends, and can be in any 360 degree angle; this works while drifting forward as well, and it even works to move backwards and attack behind her trajectory. The extended drift is a maneuver that is mainly useful for strafe attacks, but she may also be prone to being hit due to lower speed.

---Berserk Mode: Turn on with D-Left when Caim has his spell meter bars all filled to 100%, even if he only has 1-4 depending on weapon level. The meter will be consumed and health will slowly drain to 1%. Caim cannot be staggered nor killed in this mode, and once health reaches 1%, it will regenerate to the amount of spell meter he has when it ends. This means healing can only be as much as the spell bars he has;25%/50%/75%/100% depending on weapon level. Attack enemies to ensure you end with high spell meter. Switching weapon cancels Berserk. Berserk can be toggled off too, but no spell meter will be returned when it's canceled. Command Stick-down+L2+cross will make Caim do his DoD2 Boss spell at nearest enemy for 1 spell cost. Double jump r1 casts caim's equipped weapon spell for 1 spell cost.

---Allies: All allies will heal 1% health per kill. Seere can freeze enemies for 5 seconds with sprint or double jump r1. the cooldown for an enemy being froze again is 10 seconds. on 2nd summon its 6 seconds/ 12 cooldown, on 3rd is 7 seconds/14 cooldown. Leonard attack range will grow as he maxes out at 200 kills. His progress is retained through all 3 summons. Arioch has clones that copy her attacks as they home on enemies. Allies can be unsummoned at any time, but still consumes that summon charge.

---If performance drops from too many surrounding enemies, toggling off enemy health bars may help reduce the fps hit.

---Leave PCSX2's built-in "Widescreen 16:9" game patch OFF: the pnach contains its own widescreen and widescreen HUD (inside Display, HUD and menus). Set the PCSX2 aspect ratio to 16:9.

---Start from a full boot (not a save state made before the pnach was applied) – the mod hooks code and memory that are set up at boot.


***Notes on this mod's Limits***
There are some things that I could not solve. Pre-mission menus where allies and weapons are selected, these menus are low quality and modding them breaks it's visuals easily, or attempts to modify them simply didn't work. The best I could do was keep widescreen, and fix enough broken text and textures to make it serviceable, even if it looks low quality. The menus in general were more of a pain to modify through memory editing than nearly anything else, surprisingly.

Another small bug is aerial stage enemies possibly flickering. This might be attributed to PCSX2 emulation, but I assume it could be fixed anyway. It is small enough of a bug that it's hard to replicate and find a lead into. I also tried to fix this very early into building this mod and I still couldn't solve it. This might be the only gameplay bug I have encountered and couldn't fix, but again it is more rare anyway.


### Tested configuration

- CPU: Intel Core i7-13620H (10 cores / 16 threads), 32 GB RAM
- GPU: NVIDIA GeForce RTX 4060 Laptop GPU
- PCSX2: Vulkan renderer, 3x internal resolution, 16x anisotropic, mipmaps on, VSync on, FXAA on
- The mod's render distance and per-frame work are light; the settings above are not a minimum, they are what it was developed on.
