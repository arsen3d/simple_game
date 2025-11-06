# Story 1.1: First-Person Character Controller with Mouse Look

Status: ready-for-dev

## Story

As a **player**,
I want **responsive first-person movement controls with mouse-driven camera control**,
so that **I can navigate the arena smoothly and chase the ball with precise control**.

## Acceptance Criteria

1. **WASD Movement Implementation**
   - W key moves character forward relative to camera direction
   - A key moves character left (strafe)
   - S key moves character backward
   - D key moves character right (strafe)
   - Movement is smooth and responsive with < 16ms input latency

2. **Mouse Look Camera Control**
   - Horizontal mouse movement controls yaw (left/right rotation)
   - Vertical mouse movement controls pitch (up/down look)
   - Camera rotation is smooth with no stuttering or lag
   - Mouse sensitivity is adjustable (default sensitivity value set)

3. **Physics and Collision**
   - Character uses Unreal's Character Movement Component
   - Smooth collision with walls and obstacles (no clipping)
   - Character stays grounded on flat arena floor
   - Movement speed set to appropriate value for gameplay (tunable parameter)

4. **Sprint Mechanic (Optional for MVP)**
   - Hold Shift key for speed burst
   - Sprint increases movement speed by 50-100%
   - Visual/audio feedback for sprint state (optional)

5. **Input Configuration**
   - Enhanced Input System (UE5) or legacy Input system (UE4) configured
   - Input mappings set up for WASD, Mouse, Shift
   - Mouse cursor locked/hidden during gameplay

6. **Performance**
   - Controller maintains 60+ FPS target
   - No input lag or stuttering during movement

## Tasks / Subtasks

- [ ] **Task 1: Create Character Blueprint** (AC: 1, 2, 3)
  - [ ] Create new Blueprint class derived from Character
  - [ ] Configure Character Movement Component with appropriate settings
  - [ ] Set default movement speed (300-500 units/second, tunable)
  - [ ] Configure collision capsule size for player

- [ ] **Task 2: Implement WASD Movement** (AC: 1, 3)
  - [ ] Set up Input Actions/Mappings for WASD keys
  - [ ] Implement MoveForward function (W/S keys)
  - [ ] Implement MoveRight function (A/D keys)
  - [ ] Bind input actions to movement functions
  - [ ] Test movement in all four directions

- [ ] **Task 3: Implement Mouse Look** (AC: 2, 5)
  - [ ] Set up Input Axis for Mouse X and Mouse Y
  - [ ] Implement AddControllerYawInput for horizontal look
  - [ ] Implement AddControllerPitchInput for vertical look
  - [ ] Clamp pitch rotation to prevent over-rotation (typically -89° to +89°)
  - [ ] Configure mouse cursor visibility (hidden during gameplay)
  - [ ] Set default mouse sensitivity value

- [ ] **Task 4: Configure Camera** (AC: 2)
  - [ ] Add Camera Component to character Blueprint
  - [ ] Position camera at eye level (typically 60-80 units above character origin)
  - [ ] Attach camera to character rotation (follows mouse look)
  - [ ] Set camera field of view (90-100 degrees typical for FPS)

- [ ] **Task 5: Implement Sprint Mechanic (Optional)** (AC: 4)
  - [ ] Set up Input Action for Shift key
  - [ ] Implement sprint speed multiplier (1.5-2.0x base speed)
  - [ ] Toggle sprint state on Shift press/release
  - [ ] Update Character Movement max walk speed during sprint

- [ ] **Task 6: Testing and Validation** (AC: All)
  - [ ] Test WASD movement in test arena
  - [ ] Verify mouse look rotation (yaw and pitch)
  - [ ] Test collision with walls and obstacles
  - [ ] Verify movement feels responsive and smooth
  - [ ] Measure and verify input latency < 16ms
  - [ ] Confirm 60+ FPS performance
  - [ ] Test sprint mechanic if implemented

## Dev Notes

### Core Implementation Notes

**Unreal Engine Version:**
- Target: Unreal Engine 5 (fallback to UE4 if needed)
- Use Enhanced Input System (UE5 recommended) or legacy Input system (UE4)

**Character Movement Component Settings:**
- Max Walk Speed: 300-500 units/second (tunable, balance with ball speed)
- Sprint Speed: 450-750 units/second (if sprint implemented)
- Ground Friction: 8.0 (default, adjust for responsiveness)
- Braking Deceleration Walking: 2048 (default, adjust for snappier stops)

**Input Configuration:**
- Enhanced Input (UE5): Create Input Action assets for MoveForward, MoveRight, Look
- Legacy Input (UE4): Use Axis Mappings in Project Settings
- Mouse sensitivity range: 0.5 - 2.0 (default 1.0)

**Camera Setup:**
- Camera Component attached to character root
- Position: X=0, Y=0, Z=70 (eye level, adjust as needed)
- FOV: 90-100 degrees (standard FPS feel)
- No camera lag or interpolation for immediate response

**Testing Focus:**
- Movement responsiveness and "feel"
- Camera smoothness and precision
- Collision behavior with arena geometry
- Performance metrics (FPS, input latency)

### Project Structure Notes

**Expected Blueprint Location:**
- `/Content/Blueprints/Characters/BP_PlayerCharacter.uasset`

**Expected Input Assets (if UE5):**
- `/Content/Input/Actions/IA_Move.uasset` (Vector2D for WASD)
- `/Content/Input/Actions/IA_Look.uasset` (Vector2D for Mouse)
- `/Content/Input/Actions/IA_Sprint.uasset` (Boolean for Shift)
- `/Content/Input/IMC_Default.uasset` (Input Mapping Context)

**Expected Input Bindings (if UE4):**
- Axis Mappings: MoveForward (W=1, S=-1), MoveRight (D=1, A=-1)
- Axis Mappings: Turn (Mouse X), LookUp (Mouse Y)
- Action Mappings: Sprint (Shift)

### References

- [Source: [GDD.md](../GDD.md#game-mechanics) - Primary Mechanics > Movement System]
- [Source: [GDD.md](../GDD.md#controls-and-input) - Controls and Input section]
- [Source: [GDD.md](../GDD.md#technical-specifications) - Performance Requirements]
- [Source: [GDD.md](../GDD.md#development-epics) - Epic 1: Core Mechanics]

**Key GDD Requirements:**
- First-person WASD movement with standard FPS controls
- Mouse look for camera control (yaw and pitch)
- Sprint mechanic optional but recommended
- Smooth collision using Character Movement Component
- Target: < 16ms input latency, 60+ FPS

## Dev Agent Record

### Context Reference

- [1-1-first-person-character-controller-with-mouse-look.context.xml](1-1-first-person-character-controller-with-mouse-look.context.xml)

### Agent Model Used

<!-- Will be populated by dev agent -->

### Debug Log References

<!-- Will be populated by dev agent during implementation -->

### Completion Notes List

<!-- Will be populated by dev agent after story completion -->

### File List

<!-- Will be populated by dev agent with created/modified files -->
