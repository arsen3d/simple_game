# Ball Chase - Game Design Document

**Author:** arsen
**Game Type:** Action/Arcade - Physics-based
**Target Platform(s):** PC (Windows)

---

## Executive Summary

### Core Concept

A first-person physics-based pursuit game where players chase an intelligent ball that actively evades capture. The ball reacts to player proximity, creating a dynamic cat-and-mouse gameplay loop in arena environments with strategic obstacles.

### Target Audience

**Demographics:** Casual gamers aged 16-35 who enjoy quick, skill-based experiences

**Gaming Preferences:** Players who appreciate physics-based games, enjoy mastery-based challenges, and value tight controls. Fans of games like Rocket League, Fall Guys, and Super Monkey Ball.

**Behavioral Characteristics:** Short session players looking for "one more try" gameplay loops, appreciate skill progression, enjoy competing for high scores or speedruns.

### Unique Selling Points (USPs)

1. **Unique Core Loop:** First-person perspective on ball-chasing creates fresh gameplay feel
2. **Pure Skill Focus:** No randomness, pure player skill vs. predictable AI behavior
3. **Instant Accessibility:** No tutorial needed - concept is immediately clear
4. **Escalating Challenge:** Built-in progression system through speed scaling
5. **Technical Showcase:** Demonstrates Unreal Engine physics and AI capabilities

---

## Goals and Context

### Project Goals

1. **Primary Goal:** Create a functional prototype demonstrating Unreal Engine physics and AI capabilities within 2-4 weeks
2. **Portfolio Goal:** Produce a portfolio-ready project showcasing game development competency
3. **Learning Goal:** Master Unreal Engine physics systems, first-person controls, and AI behavior implementation

### Background and Rationale

This is a learning/portfolio project designed to test the BMAD workflow for game creation from scratch while building practical Unreal Engine skills. The simple but engaging core concept allows focus on execution quality rather than scope management, making it ideal for skill development and portfolio presentation.

**Why This Game:**
- Physics-based casual games continue to perform well on Steam and Epic Store
- Simple core mechanics with high skill ceilings attract dedicated communities
- Market gap: Limited direct competition in first-person ball-chasing genre
- Evergreen genre with consistent demand

---

## Core Gameplay

### Game Pillars

1. **Responsive Movement** - Tight, precise first-person controls with mouse look and WASD movement
2. **Predictive Pursuit** - Reading ball behavior patterns and anticipating escape routes
3. **Environmental Mastery** - Using obstacles strategically to corner and intercept the ball
4. **Escalating Challenge** - Progressive difficulty through increased ball speed and smarter evasion

### Core Gameplay Loop

1. **Observe** - Player spawns, sees ball in arena
2. **Chase** - Player moves toward ball using WASD + mouse look
3. **React** - Ball detects proximity (2m radius) and rolls away using physics
4. **Strategize** - Player uses obstacles to corner and predict ball movement
5. **Capture** - Player gets within 0.5m trigger range
6. **Reward** - Score increments, audio/visual feedback, brief celebration
7. **Escalate** - Ball respawns with increased speed
8. **Repeat** - Loop continues with increasing difficulty

### Win/Loss Conditions

**Win Conditions:**
- Successfully capture the ball (triggers score increment)
- Achieve personal high score
- Complete X captures in a row (streak bonus - optional feature)

**Loss Conditions:**
- No traditional "loss" - game is endless arcade style
- Failure state: Ball becomes too fast to catch (player can restart)
- Optional: Time limit mode where failure to catch within time = game over

---

## Game Mechanics

### Primary Mechanics

**Movement System:**
- First-person WASD movement with standard FPS controls
- Mouse look for camera control (yaw and pitch)
- Sprint mechanic: Hold Shift for short bursts of speed (optional stamina system)
- Smooth collision with walls and obstacles using Unreal's Character Movement Component

**Ball AI Behavior:**
- **Proximity Detection:** Ball constantly checks distance to player (sphere overlap or distance check)
- **Evasion Trigger:** When player enters 2-meter radius, ball activates evasion
- **Evasion Logic:** Calculate vector away from player position, apply physics impulse/force
- **Speed Scaling:** Ball velocity multiplier increases by 10-15% with each successful capture
- **Boundary Awareness:** Collision with arena bounds triggers direction change to stay in play area
- **Physics-Driven:** Uses Unreal's physics simulation for realistic rolling behavior

**Capture Mechanic:**
- **Trigger Zone:** Player collision capsule overlaps with ball (0.5m capture radius)
- **Visual Feedback:** Particle effect burst, ball color change/flash
- **Audio Feedback:** Success sound effect (high priority)
- **Score System:** Increment score counter, track current score and high score
- **Ball Respawn:** Brief pause (0.5-1 second), ball teleports to random valid spawn point
- **Difficulty Increase:** Apply speed multiplier to ball for next round

**Arena Elements:**
- **Static Obstacles:** Box/cylinder primitives acting as walls and barriers
- **Walls and Boundaries:** Arena perimeter to limit play space
- **Visual Distinction:** High contrast materials (bright ball vs neutral arena)
- **Spawn Points:** Predefined locations for ball respawn (avoid player proximity)

### Controls and Input

**PC (Keyboard + Mouse):**
- **W/A/S/D** - Movement (forward/left/back/right)
- **Mouse** - Camera look (yaw/pitch)
- **Shift** - Sprint (optional)
- **Spacebar** - Jump (optional, may not be needed for MVP)
- **ESC** - Pause menu
- **R** - Restart game (reset score and ball speed)

**Input Handling:**
- Enhanced Input System (UE5) or legacy Input system (UE4)
- Mouse sensitivity settings in options menu
- Configurable key bindings (optional for MVP)

---

## Action/Arcade Game Specific Sections

### Score System

**Scoring Mechanics:**
- +1 point per successful ball capture
- Optional: Combo multiplier for consecutive captures without missing
- Optional: Time bonus for quick captures

**High Score Tracking:**
- Session high score (resets on game close)
- Optional: Persistent high score saved to local file
- Optional: Leaderboard integration for score comparison

**Score Display:**
- HUD element showing current score (top-left or center-top)
- High score display
- Optional: Score popup/feedback on capture

### Difficulty Progression

**Speed Scaling System:**
- Base ball speed: 300 units/second (tunable parameter)
- Speed multiplier: Starts at 1.0x
- Increment per capture: +0.10-0.15x (10-15% increase)
- Maximum speed cap: 3.0-4.0x (prevents impossible gameplay)
- Speed formula: `current_speed = base_speed * (1.0 + captures * 0.15)`

**AI Behavior Progression (Optional Enhancements):**
- Early captures: Predictable straight-line evasion
- Mid captures: Add slight randomness to direction
- Late captures: More erratic movement patterns

**Arena Modifications (Optional):**
- Dynamic obstacle spawning at higher scores
- Arena size reduction for added difficulty
- Multiple balls at high scores

### Power-ups and Pickups (Optional - Post-MVP)

**Potential Power-ups:**
- Speed Boost - Temporary player speed increase
- Slow Ball - Temporarily reduces ball speed
- Freeze - Stops ball for 2 seconds
- Magnet - Increases capture radius temporarily

**Implementation:**
- Spawn at random locations every 30 seconds
- Pickup on player collision
- Duration-based effects with visual timers

---

## Progression and Balance

### Player Progression

**Skill-Based Progression:**
- No traditional leveling or unlocks
- Progression through player skill mastery
- Learning ball behavior patterns
- Improving reaction time and prediction
- Mastering arena layout and obstacle use

**Optional Progression Systems (Post-MVP):**
- Unlock new arenas after X captures
- Unlock visual customizations (ball skins, trail effects)
- Achievement system for milestones

### Difficulty Curve

**Pacing Rhythm:**
- **Captures 1-5:** Easy, players learn controls and ball behavior
- **Captures 6-15:** Moderate, ball speed increases noticeably
- **Captures 16-30:** Challenging, requires strategy and prediction
- **Captures 31+:** Expert, maximum speed and skill required

**Accessibility Options:**
- Difficulty presets: Easy (slower scaling), Normal, Hard (faster scaling)
- Optional handicaps: Larger capture radius, slower ball
- Assistive features: Ball trail visualization, predicted path indicator

### Economy and Resources

**Not Applicable** - This game has no economy or resource management systems. Score is the only tracked metric.

---

## Level Design Framework

### Level Types

**MVP: Single Arena**
- Square or rectangular play area (20x20 to 30x30 meters)
- 5-8 static obstacles (boxes, cylinders) creating strategic paths
- Clear boundaries (walls) to contain gameplay
- Flat floor for consistent physics behavior

**Post-MVP Arena Variations:**
1. **Obstacle Course** - More complex obstacle layouts
2. **Multi-level Arena** - Platforms at different heights
3. **Narrow Corridors** - Tighter spaces for advanced play
4. **Open Field** - Minimal obstacles, pure chase
5. **Maze Arena** - Labyrinthine layout

### Level Progression

**MVP:**
- Single arena, no progression
- All gameplay in one consistent environment

**Post-MVP:**
- Arena unlock system based on score milestones
- Progressive complexity (simple → complex layouts)
- Player choice of arena before starting session

---

## Art and Audio Direction

### Art Style

**Visual Direction:**
- Clean, minimalist 3D aesthetic
- Strong color contrast for gameplay clarity
- Inspired by Superhot's minimalism and Portal's clean environments

**Color Palette:**
- Ball: Bright, high-visibility (vibrant red or orange)
- Arena: Neutral (gray/white) for maximum contrast
- Obstacles: Mid-tone gray
- UI: High contrast (white text on dark background)

**Technical Approach:**
- 100% Unreal Engine starter content materials
- Simple geometric shapes (spheres, boxes, cylinders)
- Flat-shaded or simple PBR materials
- Focus on readability over visual complexity

### Audio and Music

**Music:**
- Upbeat, energetic background track (optional for MVP)
- Looping instrumental electronic music
- Non-intrusive, maintains focus on gameplay

**Sound Effects (Priority Order):**
1. **Ball Capture** (HIGH) - Satisfying "ding" or "pop" sound
2. **Ball Rolling** (MEDIUM) - Subtle rolling/movement sound
3. **Player Footsteps** (LOW) - Basic movement feedback
4. **UI Sounds** (LOW) - Menu clicks and interactions
5. **Ambient** (LOW) - Optional subtle background ambience

**Audio Production:**
- Free sound libraries (freesound.org, Unreal Marketplace)
- Simple audio mixing
- Volume controls in settings

---

## Technical Specifications

### Performance Requirements

**Target Frame Rate:** 60 FPS minimum
**Resolution:** 1920x1080 (scalable to 4K)
**Load Times:** < 3 seconds for arena load
**Memory:** < 2GB RAM usage

**Platform-Specific:**
- PC: Mid-range gaming PC (GTX 1060 equivalent or better)
- Smooth physics simulation at all times
- Responsive input with < 16ms input lag

### Platform-Specific Details

**PC (Windows):**
- Engine: Unreal Engine 5 (or UE4 if hardware limited)
- Graphics API: DirectX 11/12
- Input: Keyboard + Mouse (primary), Gamepad (optional)
- Settings: Graphics quality options, mouse sensitivity, audio volume
- Window modes: Fullscreen, windowed, borderless

**Future Platforms (Consideration):**
- macOS, Linux (Unreal cross-platform capability)
- Gamepad-only controls for potential console ports

### Asset Requirements

**Art Assets:**
- 3D Models: Sphere (ball), boxes/cylinders (obstacles), floor plane
- Materials: 5-10 simple materials from UE starter content
- Particle Effects: 1-2 simple particle systems (capture effect)
- UI: Score display, menu screens (text-based, minimal graphics)

**Audio Assets:**
- Music: 1 looping track (2-3 minutes) - OPTIONAL
- SFX: 5-10 sound effects
  - Ball capture (success)
  - Ball rolling (loop)
  - Footsteps (loop)
  - UI clicks
  - Game start/reset

**Total Asset Volume (MVP):** < 100MB

**Asset Pipeline:**
- No custom modeling required
- All assets from Unreal starter content or free marketplace
- Simple material tweaks for color variations

---

## Development Epics

### Epic Structure

**Epic 1: Core Mechanics (Must Have)**
- Story 1.1: First-person character controller with mouse look
- Story 1.2: Basic arena environment setup
- Story 1.3: Physics-based ball with rolling behavior
- Story 1.4: Proximity detection system for ball AI
- Story 1.5: Ball evasion logic implementation
- Story 1.6: Capture mechanic with collision detection
- Story 1.7: Score tracking system

**Epic 2: Game Loop & Progression (Must Have)**
- Story 2.1: Ball respawn system
- Story 2.2: Speed scaling implementation
- Story 2.3: Difficulty progression balancing
- Story 2.4: High score tracking

**Epic 3: UI & Feedback (Must Have)**
- Story 3.1: HUD with score display
- Story 3.2: Main menu screen
- Story 3.3: Pause menu functionality
- Story 3.4: Visual feedback for captures
- Story 3.5: Audio feedback implementation

**Epic 4: Polish & Balance (Should Have)**
- Story 4.1: Arena obstacle layout optimization
- Story 4.2: Ball physics tuning and feel
- Story 4.3: Player movement polish
- Story 4.4: Audio mixing and balance
- Story 4.5: Playtesting and iteration

**Epic 5: Additional Content (Nice to Have - Post-MVP)**
- Story 5.1: Multiple arena layouts
- Story 5.2: Visual customization options
- Story 5.3: Achievement system
- Story 5.4: Leaderboard integration

---

## Success Metrics

### Technical Metrics

- **Frame Rate:** Maintain 60+ FPS on target hardware
- **Load Time:** Arena loads in < 3 seconds
- **Input Latency:** < 16ms input response time
- **Crash Rate:** Zero critical crashes during 1-hour playtest sessions
- **Memory Usage:** < 2GB RAM consumption

### Gameplay Metrics

- **Average Session Length:** > 3 minutes
- **Captures Per Session:** Track average captures before quit
- **Difficulty Curve:** 50% of testers reach 10+ captures, 20% reach 20+ captures
- **Player Retention:** Players attempt multiple sessions
- **Core Loop Satisfaction:** Positive feedback on "feel" and responsiveness from playtesters
- **Tutorial Effectiveness:** 90%+ of players understand mechanics without explicit tutorial

**Measurement Methods:**
- Internal playtesting with 5-10 participants
- Session recordings and observation
- Post-play surveys
- Analytics logging (optional)

---

## Out of Scope

**Explicitly NOT included in MVP:**
- Multiplayer functionality (local or online)
- Multiple game modes (time attack, survival, etc.)
- Narrative or story elements
- Complex visual effects or cinematics
- Multiple ball types or behaviors
- Power-up systems
- Mobile platform support
- VR support
- Steam integration (achievements, cloud saves)
- Replay system
- Level editor

**May be added post-MVP based on feedback and time:**
- Additional arenas
- Visual customization
- Local leaderboards
- Sound/music options

---

## Assumptions and Dependencies

**Technical Assumptions:**
- Unreal Engine 5 (or UE4) is installed and functional
- Development PC meets minimum Unreal Engine requirements
- Physics engine behavior will remain consistent and predictable
- Starter content provides sufficient assets for MVP

**Team Capabilities:**
- Solo developer (arsen) has or will acquire:
  - Basic Unreal Engine Blueprint knowledge
  - Understanding of physics systems
  - Basic 3D game development concepts
  - UI implementation skills

**Dependencies:**
- Unreal Engine (free for development)
- Free asset libraries (sounds from freesound.org or UE marketplace)
- No third-party plugins required for MVP

**Resource Dependencies:**
- Development time: 2-4 weeks
- Testing hardware: Mid-range gaming PC
- Playtesters: 5-10 volunteers for feedback

**External Factors:**
- Learning curve for Unreal Engine may impact timeline
- Physics tuning may require significant iteration
- No budget constraints (all free resources)
