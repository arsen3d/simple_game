# Story 1.1 Implementation Guide: First-Person Character Controller

**Project:** Ball Chase
**Engine:** Unreal Engine 5.3
**Story:** 1-1-first-person-character-controller-with-mouse-look
**Generated:** 2025-11-05

---

## Overview

This guide provides step-by-step instructions for implementing the first-person character controller with mouse look controls in Unreal Engine 5.3. Follow these instructions in order, checking off each task as you complete it.

---

## Task 1: Create Character Blueprint

### Step 1.1: Create Blueprint Class

1. Open your Unreal project: `unreal/unreal.uproject`
2. In the Content Browser, create folder structure:
   - Right-click in Content root → New Folder → `Blueprints`
   - Inside Blueprints → New Folder → `Characters`
3. Navigate to `Content/Blueprints/Characters/`
4. Right-click → Blueprint Class → Character
5. Name it: `BP_PlayerCharacter`
6. Double-click to open the Blueprint Editor

### Step 1.2: Configure Character Movement Component

1. In BP_PlayerCharacter, select **Character Movement** component (left panel)
2. In Details panel (right), configure these settings:
   - **Max Walk Speed:** `400` (units/second - balanced for chasing gameplay)
   - **Ground Friction:** `8.0` (default)
   - **Braking Deceleration Walking:** `2048` (default)
   - **Air Control:** `0.2` (default, keep grounded feel)

### Step 1.3: Configure Collision Capsule

1. Select **CapsuleComponent** (root component)
2. In Details panel:
   - **Capsule Half Height:** `88.0` (default, human height)
   - **Capsule Radius:** `42.0` (default, human width)
3. Compile and Save

**✓ Task 1 Complete:** Character Blueprint created with proper movement settings

---

## Task 2: Implement WASD Movement

### Step 2.1: Set Up Enhanced Input Actions (UE5)

1. In Content Browser, create folder: `Content/Input/`
2. Create Input Actions:
   - Right-click → Input → Input Action
   - Name: `IA_Move`
   - Open it, set **Value Type:** `Axis 2D (Vector2D)`
   - Save
3. Create another Input Action:
   - Name: `IA_Look`
   - Set **Value Type:** `Axis 2D (Vector2D)`
   - Save

### Step 2.2: Create Input Mapping Context

1. In `Content/Input/`:
   - Right-click → Input → Input Mapping Context
   - Name: `IMC_Default`
2. Open IMC_Default:
3. Add **IA_Move** mapping:
   - Click `+` next to Mappings
   - Select `IA_Move` action
   - Add mappings:
     - **W key:** Click `+`, select Keyboard W, Modifiers: Scale = (0, 1, 0) [Forward]
     - **S key:** Click `+`, select Keyboard S, Modifiers: Scale = (0, -1, 0) [Backward]
     - **A key:** Click `+`, select Keyboard A, Modifiers: Scale = (-1, 0, 0) [Left]
     - **D key:** Click `+`, select Keyboard D, Modifiers: Scale = (1, 0, 0) [Right]
4. Add **IA_Look** mapping:
   - Click `+` next to Mappings
   - Select `IA_Look` action
   - Add mappings:
     - **Mouse XY 2D Axis:** Click `+`, select Mouse → Mouse XY 2D-Axis
5. Save

### Step 2.3: Implement Movement in Blueprint

1. Open `BP_PlayerCharacter`
2. Go to Event Graph
3. Add Enhanced Input nodes:
   - Right-click → Input → Enhanced Input → IA_Move → Add event for IA_Move
4. From IA_Move output:
   - Get Action Value → Break Vector
   - X output → Connect to **Add Movement Input** → World Direction: Get Actor Forward Vector
   - Y output → Connect to **Add Movement Input** → World Direction: Get Actor Right Vector
5. Compile and Save

**✓ Task 2 Complete:** WASD movement implemented with Enhanced Input

---

## Task 3: Implement Mouse Look

### Step 3.1: Add Mouse Look Blueprint Logic

1. In BP_PlayerCharacter Event Graph
2. Add Enhanced Input node for IA_Look:
   - Right-click → Input → Enhanced Input → IA_Look → Add event for IA_Look
3. From IA_Look output:
   - Get Action Value → Break Vector
   - X output → **Add Controller Yaw Input** (horizontal rotation)
   - Y output → **Add Controller Pitch Input** (vertical rotation)

### Step 3.2: Clamp Pitch Rotation

1. Select Character Movement Component
2. In Details panel:
   - Find **Use Controller Rotation Yaw:** Check this ✓
   - Find **Orient Rotation to Movement:** Uncheck this
   - **Use Controller Desired Rotation:** Uncheck this

### Step 3.3: Configure Mouse Cursor

1. In BP_PlayerCharacter, go to Event Graph
2. Find **Event BeginPlay** node (or create it)
3. From BeginPlay:
   - **Get Player Controller** → **Set Show Mouse Cursor** → Uncheck "Show Mouse Cursor"
   - Also connect → **Set Input Mode Game Only**
4. Compile and Save

### Step 3.4: Set Mouse Sensitivity (Default)

**Note:** Mouse sensitivity of 1.0 is default. We'll add adjustable sensitivity in options menu in a later story. For now, the default UE5 sensitivity is appropriate.

**✓ Task 3 Complete:** Mouse look implemented with pitch/yaw control and hidden cursor

---

## Task 4: Configure Camera

### Step 4.1: Add Camera Component

1. In BP_PlayerCharacter, go to Components panel (Viewport tab)
2. Click **Add** button → Camera → **Camera Component**
3. Name it: `FirstPersonCamera`
4. In Details panel:
   - **Location:** X=0, Y=0, Z=70 (eye level)
   - **Rotation:** X=0, Y=0, Z=0 (leave at defaults)
   - **Field of View:** `90.0` (standard FPS FOV)
   - **Auto Activate:** ✓ (checked)

### Step 4.2: Attach Camera to Character Rotation

**Note:** Camera is automatically attached to character and will follow controller rotation because we enabled "Use Controller Rotation Yaw" in Task 3.

### Step 4.3: Disable Camera Lag

1. Select FirstPersonCamera component
2. In Details panel, ensure:
   - **Use Pawn Control Rotation:** ✓ (checked - follows controller)
   - **Enable Camera Lag:** ☐ (unchecked - immediate response)
   - **Enable Camera Rotation Lag:** ☐ (unchecked)
3. Compile and Save

**✓ Task 4 Complete:** Camera configured at eye level with immediate response

---

## Task 5: Implement Sprint Mechanic (Optional)

### Step 5.1: Create Sprint Input Action

1. In `Content/Input/`:
   - Right-click → Input → Input Action
   - Name: `IA_Sprint`
   - Set **Value Type:** `Digital (bool)`
   - Save

### Step 5.2: Add Sprint to Input Mapping Context

1. Open `IMC_Default`
2. Add mapping:
   - Click `+` next to Mappings
   - Select `IA_Sprint` action
   - Add **Left Shift** key mapping
3. Save

### Step 5.3: Implement Sprint Blueprint Logic

1. Open `BP_PlayerCharacter`
2. Add variable:
   - Click `+` in Variables panel
   - Name: `DefaultWalkSpeed`
   - Type: Float
   - Default Value: `400.0`
   - Compile
3. Add variable:
   - Name: `SprintSpeed`
   - Type: Float
   - Default Value: `700.0` (1.75x multiplier)
   - Compile
4. In Event Graph, add IA_Sprint events:
   - **IA_Sprint Started:**
     - Get Character Movement → Set Max Walk Speed → `SprintSpeed` (700)
   - **IA_Sprint Completed:**
     - Get Character Movement → Set Max Walk Speed → `DefaultWalkSpeed` (400)
5. Compile and Save

**✓ Task 5 Complete:** Sprint mechanic implemented (1.75x speed boost with Shift)

---

## Task 6: Testing and Validation

### Step 6.1: Create Test Arena

1. In Content Browser, create folder: `Content/Maps/`
2. Right-click → Level → Empty Level
3. Name: `TestArena`
4. Open the map
5. Add floor:
   - Place Actor → Basic → Plane (scale it to 100x100)
   - Or use Cube and scale to (50, 50, 0.5)
6. Add walls around perimeter:
   - Place Actor → Basic → Cube
   - Scale and position to create boundaries
7. Add 3-5 obstacles (boxes/cylinders) in the arena
8. Add lighting:
   - Place Actor → Lights → Directional Light (for sunlight)
   - Place Actor → Lights → Sky Light (for ambient)
9. Save map

### Step 6.2: Set Player Character

1. In TestArena map, go to World Settings (Window → World Settings)
2. Find **Game Mode** section
3. Set **Default Pawn Class:** `BP_PlayerCharacter`
4. Save

### Step 6.3: Manual Testing Checklist

**Test AC1 - WASD Movement:**
- [ ] Press Play (Alt+P)
- [ ] Press W → Character moves forward
- [ ] Press S → Character moves backward
- [ ] Press A → Character strafes left
- [ ] Press D → Character strafes right
- [ ] Rotate camera and test W → Movement is relative to camera direction ✓
- [ ] Movement feels smooth and responsive

**Test AC2 - Mouse Look:**
- [ ] Move mouse left/right → Character rotates (yaw)
- [ ] Move mouse up/down → Camera tilts (pitch)
- [ ] Look straight up → Pitch stops at ~89° (cannot flip over)
- [ ] Look straight down → Pitch stops at ~-89°
- [ ] Rapid mouse movements → No stuttering or lag
- [ ] Mouse cursor is hidden during gameplay ✓

**Test AC3 - Physics and Collision:**
- [ ] Walk into walls → Character stops smoothly (no clipping)
- [ ] Walk along walls → Character slides smoothly
- [ ] Walk on floor → Character stays grounded (no floating)
- [ ] Collision feels natural and responsive

**Test AC4 - Sprint (if implemented):**
- [ ] Hold Shift → Movement speed increases noticeably
- [ ] Release Shift → Movement speed returns to normal
- [ ] Sprint feels ~1.5-2x faster than walk

**Test AC5 - Input Configuration:**
- [ ] All WASD keys respond correctly
- [ ] Mouse X and Y axes control look correctly
- [ ] Shift key activates sprint (if implemented)
- [ ] Mouse cursor is hidden/locked

### Step 6.4: Performance Validation

1. While playing in editor, press **`** (tilde key) to open console
2. Type: `stat fps` → Press Enter
   - **Verify:** FPS shows 60+ consistently
3. Type: `stat unit` → Press Enter
   - **Verify:** Frame time < 16ms (16.67ms = 60 FPS)
   - **Verify:** Game thread time low (indicates good input latency)
4. Type: `t.MaxFPS 144` → Test at higher framerates if possible

**✓ Task 6 Complete:** All acceptance criteria validated and passing

---

## Completion Checklist

- [ ] Task 1: Character Blueprint created ✓
- [ ] Task 2: WASD Movement implemented ✓
- [ ] Task 3: Mouse Look implemented ✓
- [ ] Task 4: Camera configured ✓
- [ ] Task 5: Sprint mechanic implemented (optional) ✓
- [ ] Task 6: All tests passing ✓
- [ ] All acceptance criteria validated ✓
- [ ] Performance requirements met (60+ FPS, < 16ms latency) ✓

---

## Files Created

**Blueprints:**
- `Content/Blueprints/Characters/BP_PlayerCharacter.uasset`

**Input Assets (UE5 Enhanced Input):**
- `Content/Input/IA_Move.uasset`
- `Content/Input/IA_Look.uasset`
- `Content/Input/IA_Sprint.uasset` (if sprint implemented)
- `Content/Input/IMC_Default.uasset`

**Maps:**
- `Content/Maps/TestArena.umap`

---

## Next Steps

Once you've completed all tasks and verified all acceptance criteria:

1. Take screenshots or record a short video of the working character controller (optional)
2. Let me know when you're done, and I'll update the story file
3. Mark the story as ready for review

**Estimated Time:** 30-60 minutes for experienced UE users, 1-2 hours for beginners

---

## Troubleshooting

**Issue: Character doesn't move**
- Solution: Check that IA_Move is properly connected to Add Movement Input nodes
- Solution: Verify IMC_Default is set up correctly with WASD mappings

**Issue: Mouse look doesn't work**
- Solution: Check "Use Controller Rotation Yaw" is enabled on Character
- Solution: Verify IA_Look is connected to Add Controller Yaw/Pitch Input

**Issue: Camera is not at eye level**
- Solution: Select FirstPersonCamera, set Location Z to 70

**Issue: Low FPS**
- Solution: Check if playing in editor with high scalability settings
- Solution: Try PIE (Play in Editor) with lower viewport resolution

**Issue: Mouse cursor visible**
- Solution: Check Event BeginPlay has Set Show Mouse Cursor = false
- Solution: Verify Set Input Mode Game Only is called

---

**Implementation Guide Complete - Ready for Development!**
