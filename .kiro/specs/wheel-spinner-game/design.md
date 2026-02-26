# Design Document: Wheel Spinner Game

## Overview

The Wheel Spinner Game is a client-side web application that provides an interactive spinning wheel experience with realistic physics-based animation. The system operates entirely in the browser using vanilla JavaScript, HTML5 Canvas/SVG, and CSS3, requiring no backend services or external frameworks.

The application consists of three primary components: a Wheel Renderer for visual presentation, a Spin Controller for animation physics and winner selection, and an Application Controller for coordinating user interactions and state management. The architecture emphasizes separation of concerns, with clear boundaries between rendering, physics simulation, and application logic.

Key design goals include:
- Realistic spin physics with smooth 60fps animation
- Fair random winner selection with equal probability distribution
- Responsive design supporting viewports from 320px to 2560px
- Offline-first operation with localStorage persistence
- Cross-browser compatibility (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)

## Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Browser                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Application Controller                    │  │
│  │  - Event coordination                                  │  │
│  │  - State management                                    │  │
│  │  - Configuration persistence                           │  │
│  └───────┬──────────────────────┬────────────────────────┘  │
│          │                      │                            │
│  ┌───────▼──────────┐   ┌──────▼─────────────┐             │
│  │  Wheel Renderer  │   │  Spin Controller   │             │
│  │  - Canvas/SVG    │   │  - Physics engine  │             │
│  │  - Visual update │   │  - Random gen      │             │
│  │  - Scaling       │   │  - Winner calc     │             │
│  └──────────────────┘   └────────────────────┘             │
│          │                      │                            │
│  ┌───────▼──────────────────────▼────────────────────────┐  │
│  │              Browser APIs                              │  │
│  │  - Canvas/SVG API                                      │  │
│  │  - requestAnimationFrame                               │  │
│  │  - localStorage                                        │  │
│  │  - Web Audio API (optional)                            │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

**Application Controller (app.js)**
- Initializes all components and manages application lifecycle
- Handles user interactions (button clicks, configuration changes)
- Coordinates between Wheel Renderer and Spin Controller
- Manages configuration persistence via localStorage
- Controls sound effects and user preferences
- Maintains application state (spinning, idle, result display)

**Wheel Renderer (wheel.js)**
- Renders the wheel visual using HTML5 Canvas or SVG
- Draws segments with colors, labels, and borders
- Renders the pointer indicator
- Updates wheel rotation during animation
- Handles responsive scaling based on viewport
- Provides methods for highlighting winner segments

**Spin Controller (spinner.js)**
- Generates random rotation angles for spins
- Implements physics-based animation using requestAnimationFrame
- Applies easing functions for realistic deceleration
- Calculates winner segment based on final rotation
- Manages animation timing and frame updates
- Ensures fair probability distribution across segments

### Technology Stack

- **HTML5**: Structure and Canvas element
- **CSS3**: Styling, layout, and supplementary animations
- **Vanilla JavaScript (ES6+)**: All application logic
- **Canvas API or SVG**: Wheel rendering (Canvas recommended for performance)
- **requestAnimationFrame**: Smooth 60fps animation
- **localStorage**: Configuration and preference persistence
- **Web Audio API**: Optional sound effects

### Design Patterns

**Module Pattern**: Each component (app.js, wheel.js, spinner.js) uses the module pattern to encapsulate internal state and expose only necessary public methods.

**Observer Pattern**: The Application Controller acts as a mediator, observing user events and coordinating component responses.

**Strategy Pattern**: The rendering approach (Canvas vs SVG) can be selected based on browser capabilities or performance requirements.

## Components and Interfaces

### Wheel Renderer Component

**Purpose**: Manages all visual rendering of the wheel, including segments, labels, colors, and pointer.

**Public Interface**:

```javascript
class WheelRenderer {
  /**
   * Initialize the wheel renderer
   * @param {HTMLCanvasElement|SVGElement} container - The rendering container
   * @param {Object} options - Configuration options
   */
  constructor(container, options = {})
  
  /**
   * Render the wheel with current configuration
   * @param {Array<Segment>} segments - Array of segment objects
   * @param {number} rotationAngle - Current rotation in degrees
   */
  render(segments, rotationAngle)
  
  /**
   * Highlight the winner segment
   * @param {number} segmentIndex - Index of winning segment
   */
  highlightWinner(segmentIndex)
  
  /**
   * Clear winner highlighting
   */
  clearHighlight()
  
  /**
   * Update wheel size based on viewport
   * @param {number} viewportWidth - Current viewport width
   * @param {number} viewportHeight - Current viewport height
   */
  updateSize(viewportWidth, viewportHeight)
  
  /**
   * Get the current wheel diameter
   * @returns {number} Diameter in pixels
   */
  getDiameter()
}
```

**Internal Methods**:
- `drawSegment(segment, startAngle, endAngle, rotationAngle)`: Draws a single segment
- `drawPointer()`: Draws the fixed pointer indicator
- `drawLabel(text, angle, radius)`: Draws text label on segment
- `calculateDiameter(viewportWidth, viewportHeight)`: Determines appropriate wheel size
- `polarToCartesian(angle, radius)`: Converts polar coordinates to Cartesian

**Rendering Approach (Canvas)**:
1. Clear the canvas
2. Save canvas state
3. Translate to center point
4. Rotate by current rotation angle
5. For each segment:
   - Calculate start and end angles
   - Draw segment wedge with fill color
   - Draw segment border
   - Draw label text
6. Restore canvas state
7. Draw pointer at fixed position

### Spin Controller Component

**Purpose**: Manages spin physics, animation timing, and winner calculation.

**Public Interface**:

```javascript
class SpinController {
  /**
   * Initialize the spin controller
   * @param {Object} options - Configuration options
   */
  constructor(options = {})
  
  /**
   * Start a new spin animation
   * @param {number} segmentCount - Number of segments on wheel
   * @param {Function} onFrame - Callback for each animation frame
   * @param {Function} onComplete - Callback when spin completes
   * @returns {Promise<number>} Resolves with winner segment index
   */
  startSpin(segmentCount, onFrame, onComplete)
  
  /**
   * Stop the current spin (if any)
   */
  stopSpin()
  
  /**
   * Check if a spin is currently in progress
   * @returns {boolean}
   */
  isSpinning()
  
  /**
   * Calculate winner segment from final rotation angle
   * @param {number} finalAngle - Final rotation angle in degrees
   * @param {number} segmentCount - Number of segments
   * @returns {number} Winner segment index (0-based)
   */
  calculateWinner(finalAngle, segmentCount)
}
```

**Internal Methods**:
- `generateRandomRotation()`: Generates rotation angle between 1800-3600 degrees
- `generateSpinDuration()`: Generates duration between 3000-5000ms
- `easingFunction(t)`: Cubic-bezier easing for deceleration
- `animate(timestamp)`: Animation loop using requestAnimationFrame
- `normalizeAngle(angle)`: Normalizes angle to 0-360 range

**Animation Algorithm**:
1. Generate random target rotation (1800-3600 degrees)
2. Generate random duration (3000-5000ms)
3. Record start timestamp
4. For each frame:
   - Calculate elapsed time
   - Calculate progress (0 to 1)
   - Apply easing function to progress
   - Calculate current rotation = targetRotation × easedProgress
   - Call onFrame callback with current rotation
   - If elapsed >= duration, complete animation
5. Calculate winner segment
6. Call onComplete callback with winner index

**Easing Function**:
```javascript
// Cubic-bezier ease-out: (0.25, 0.1, 0.25, 1.0)
function easingFunction(t) {
  return 1 - Math.pow(1 - t, 3);
}
```

**Winner Calculation Algorithm**:
1. Normalize final rotation angle to 0-360 range
2. Calculate pointer angle (typically 90 degrees - top of wheel)
3. Calculate relative angle = (pointerAngle - finalRotation) % 360
4. Ensure relative angle is positive (add 360 if negative)
5. Calculate segment size = 360 / segmentCount
6. Winner index = floor(relativeAngle / segmentSize)

### Application Controller Component

**Purpose**: Coordinates all components, manages state, handles user interactions, and persists configuration.

**Public Interface**:

```javascript
class AppController {
  /**
   * Initialize the application
   */
  constructor()
  
  /**
   * Start the application
   */
  init()
  
  /**
   * Update wheel configuration
   * @param {Array<Segment>} segments - New segment configuration
   */
  updateConfiguration(segments)
  
  /**
   * Trigger a spin
   */
  spin()
  
  /**
   * Reset the wheel to initial state
   */
  reset()
  
  /**
   * Toggle sound effects
   * @param {boolean} enabled - Enable or disable sounds
   */
  toggleSound(enabled)
}
```

**Internal Methods**:
- `loadConfiguration()`: Load config from localStorage
- `saveConfiguration()`: Save config to localStorage
- `validateConfiguration(config)`: Validate loaded configuration
- `getDefaultConfiguration()`: Return default 8-segment config
- `handleSpinComplete(winnerIndex)`: Process spin completion
- `updateUI()`: Update UI elements based on state
- `setupEventListeners()`: Attach event handlers
- `preloadAudio()`: Load sound effect files
- `playSound(soundType)`: Play specified sound effect

**State Management**:
```javascript
const AppState = {
  IDLE: 'idle',           // Ready for user interaction
  SPINNING: 'spinning',   // Spin in progress
  SHOWING_RESULT: 'showing_result'  // Displaying winner
};
```

### Configuration Panel Component

**Purpose**: Provides UI for modifying wheel segments.

**Implementation**: HTML form with JavaScript event handlers managed by Application Controller.

**Features**:
- Add/remove segments (2-20 range)
- Edit segment labels (max 50 characters)
- Select segment colors (color picker)
- Real-time preview of changes
- Validation feedback

## Data Models

### Segment Model

Represents a single segment of the wheel.

```javascript
/**
 * @typedef {Object} Segment
 * @property {string} id - Unique identifier (UUID or index-based)
 * @property {string} label - Display text (max 50 characters)
 * @property {string} color - Hex color code (e.g., "#FF5733")
 */

// Example:
const segment = {
  id: "seg-1",
  label: "Prize A",
  color: "#FF5733"
};
```

**Validation Rules**:
- `id`: Required, unique within configuration
- `label`: Required, 1-50 characters, trimmed
- `color`: Required, valid hex format (#RRGGBB or #RGB)

### Wheel Configuration Model

Represents the complete wheel setup.

```javascript
/**
 * @typedef {Object} WheelConfiguration
 * @property {Array<Segment>} segments - Array of 2-20 segments
 * @property {number} version - Configuration schema version
 * @property {number} timestamp - Last modified timestamp
 */

// Example:
const config = {
  segments: [
    { id: "seg-1", label: "Prize A", color: "#FF5733" },
    { id: "seg-2", label: "Prize B", color: "#33FF57" },
    { id: "seg-3", label: "Prize C", color: "#3357FF" }
  ],
  version: 1,
  timestamp: Date.now()
};
```

**Validation Rules**:
- `segments`: Required array, length 2-20
- `version`: Required number, currently 1
- `timestamp`: Optional number, milliseconds since epoch

### Spin Result Model

Represents the outcome of a spin.

```javascript
/**
 * @typedef {Object} SpinResult
 * @property {number} winnerIndex - Index of winning segment (0-based)
 * @property {string} winnerLabel - Label of winning segment
 * @property {number} finalRotation - Final rotation angle in degrees
 * @property {number} duration - Actual spin duration in milliseconds
 * @property {number} timestamp - When spin completed
 */

// Example:
const result = {
  winnerIndex: 2,
  winnerLabel: "Prize C",
  finalRotation: 2547.3,
  duration: 4123,
  timestamp: Date.now()
};
```

### Application State Model

Represents the current application state.

```javascript
/**
 * @typedef {Object} ApplicationState
 * @property {string} status - Current status (idle|spinning|showing_result)
 * @property {WheelConfiguration} configuration - Current wheel config
 * @property {SpinResult|null} lastResult - Most recent spin result
 * @property {number} currentRotation - Current wheel rotation in degrees
 * @property {boolean} soundEnabled - Whether sound effects are enabled
 */

// Example:
const appState = {
  status: 'idle',
  configuration: { /* WheelConfiguration */ },
  lastResult: null,
  currentRotation: 0,
  soundEnabled: true
};
```

### LocalStorage Schema

Data persisted to browser localStorage.

```javascript
// Key: "wheelSpinnerConfig"
{
  "segments": [ /* Array of Segment objects */ ],
  "version": 1,
  "timestamp": 1234567890
}

// Key: "wheelSpinnerPreferences"
{
  "soundEnabled": true,
  "version": 1
}
```

## Algorithms

### Random Rotation Generation

Generates a random rotation angle ensuring minimum 5 full rotations (1800 degrees) and maximum 10 rotations (3600 degrees).

```javascript
function generateRandomRotation() {
  const minRotation = 1800; // 5 full rotations
  const maxRotation = 3600; // 10 full rotations
  return Math.random() * (maxRotation - minRotation) + minRotation;
}
```

### Winner Determination Algorithm

Calculates which segment wins based on final rotation and pointer position.

```javascript
function calculateWinner(finalRotation, segmentCount) {
  // Normalize rotation to 0-360 range
  const normalizedRotation = finalRotation % 360;
  
  // Pointer is at top (90 degrees in standard coordinates)
  const pointerAngle = 90;
  
  // Calculate angle relative to pointer
  let relativeAngle = (pointerAngle - normalizedRotation) % 360;
  
  // Ensure positive angle
  if (relativeAngle < 0) {
    relativeAngle += 360;
  }
  
  // Calculate segment size
  const segmentSize = 360 / segmentCount;
  
  // Determine winner index
  const winnerIndex = Math.floor(relativeAngle / segmentSize);
  
  return winnerIndex;
}
```

### Segment Angle Calculation

Calculates start and end angles for each segment.

```javascript
function calculateSegmentAngles(segmentIndex, segmentCount) {
  const segmentSize = 360 / segmentCount;
  const startAngle = segmentIndex * segmentSize;
  const endAngle = startAngle + segmentSize;
  
  return { startAngle, endAngle };
}
```

### Responsive Diameter Calculation

Determines appropriate wheel diameter based on viewport size.

```javascript
function calculateDiameter(viewportWidth, viewportHeight) {
  const minDiameter = 200;
  const maxDiameter = 600;
  
  // Use 80% of smaller viewport dimension
  const availableSpace = Math.min(viewportWidth, viewportHeight) * 0.8;
  
  // Clamp to min/max range
  return Math.max(minDiameter, Math.min(maxDiameter, availableSpace));
}
```

### Configuration Validation

Validates loaded configuration before applying.

```javascript
function validateConfiguration(config) {
  // Check structure
  if (!config || typeof config !== 'object') {
    return false;
  }
  
  // Check segments array
  if (!Array.isArray(config.segments)) {
    return false;
  }
  
  // Check segment count
  if (config.segments.length < 2 || config.segments.length > 20) {
    return false;
  }
  
  // Validate each segment
  for (const segment of config.segments) {
    if (!segment.id || !segment.label || !segment.color) {
      return false;
    }
    
    if (segment.label.length > 50) {
      return false;
    }
    
    if (!/^#[0-9A-Fa-f]{6}$/.test(segment.color)) {
      return false;
    }
  }
  
  return true;
}
```

### Easing Function Implementation

Implements cubic-bezier ease-out for realistic deceleration.

```javascript
function cubicEaseOut(t) {
  // t is progress from 0 to 1
  // Returns eased value from 0 to 1
  return 1 - Math.pow(1 - t, 3);
}

// Alternative: Custom cubic-bezier
function customEasing(t, p1x, p1y, p2x, p2y) {
  // Simplified cubic-bezier approximation
  // For production, use a proper bezier solver
  const t2 = t * t;
  const t3 = t2 * t;
  const mt = 1 - t;
  const mt2 = mt * mt;
  const mt3 = mt2 * mt;
  
  return 3 * mt2 * t * p1y + 3 * mt * t2 * p2y + t3;
}
```

## Implementation Guidance

### File Structure

```
wheel-spinner-game/
├── index.html              # Main HTML structure
├── css/
│   └── style.css          # All styling and layout
├── js/
│   ├── wheel.js           # WheelRenderer class
│   ├── spinner.js         # SpinController class
│   └── app.js             # AppController class and initialization
└── assets/
    └── sounds/
        ├── spin.mp3       # Spinning sound effect
        └── complete.mp3   # Completion sound effect
```

### Initialization Sequence

1. DOM Content Loaded event fires
2. AppController instantiated
3. AppController.init() called:
   - Load configuration from localStorage
   - Validate configuration or use defaults
   - Initialize WheelRenderer with canvas element
   - Initialize SpinController
   - Setup event listeners
   - Preload audio files (if sound enabled)
   - Render initial wheel state
   - Setup resize observer for responsive updates

### Event Flow for Spin

1. User clicks spin button
2. AppController.spin() called
3. Disable spin button, update state to SPINNING
4. Play spin sound (if enabled)
5. SpinController.startSpin() called with callbacks
6. For each animation frame:
   - SpinController calculates current rotation
   - Calls onFrame callback with rotation
   - AppController updates WheelRenderer
7. Animation completes:
   - SpinController calculates winner
   - Calls onComplete callback with winner index
   - AppController updates state to SHOWING_RESULT
   - Highlight winner segment
   - Display result
   - Play completion sound (if enabled)
   - Re-enable spin button

### Configuration Update Flow

1. User modifies segment in configuration panel
2. Input validation occurs
3. AppController.updateConfiguration() called
4. Configuration validated
5. WheelRenderer.render() called with new segments
6. Configuration serialized to JSON
7. Saved to localStorage
8. UI updated within 100ms

### Error Handling Strategy

**localStorage Errors**:
- Catch QuotaExceededError and notify user
- Fall back to in-memory configuration
- Display warning message

**Audio Loading Errors**:
- Catch and log audio load failures
- Continue operation without sound
- Update UI to reflect sound unavailable

**Canvas/SVG Errors**:
- Detect browser support on initialization
- Fall back to SVG if Canvas unavailable
- Display error message if neither supported

**Invalid Configuration**:
- Validate on load from localStorage
- Use default configuration if invalid
- Log validation errors to console

### Performance Considerations

**Animation Performance**:
- Use requestAnimationFrame for 60fps
- Minimize canvas redraws (only during animation)
- Use transform operations instead of redrawing
- Consider using OffscreenCanvas for complex wheels

**Memory Management**:
- Remove event listeners on cleanup
- Cancel animation frames when not needed
- Limit localStorage size (< 5KB typical)

**Rendering Optimization**:
- Cache segment paths for reuse
- Use layered rendering (static wheel + rotating layer)
- Debounce resize events (250ms)

### Browser Compatibility Notes

**Canvas API**: Supported in all target browsers
**requestAnimationFrame**: Supported in all target browsers
**localStorage**: Supported in all target browsers, check availability
**Web Audio API**: Supported in all target browsers, handle autoplay policies
**ES6 Features**: Use const/let, arrow functions, classes (supported in target versions)

### Accessibility Considerations

While not explicitly required, consider:
- ARIA labels for buttons and controls
- Keyboard navigation support
- Screen reader announcements for results
- High contrast mode support
- Reduced motion preference detection



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Equal Angle Distribution

*For any* valid wheel configuration with N segments where N is between 2 and 20, each segment should occupy exactly 360/N degrees, and the sum of all segment angles should equal 360 degrees within 0.1 degree tolerance.

**Validates: Requirements 1.2**

### Property 2: Complete Segment Rendering

*For any* valid wheel configuration with N segments, the rendered wheel should display exactly N segments, each with its corresponding label (up to 50 characters) and color (valid hex format).

**Validates: Requirements 1.1, 1.3**

### Property 3: Diameter Bounds Invariant

*For any* viewport dimensions between 320px and 2560px width, the calculated wheel diameter should remain between 200 pixels (minimum) and 600 pixels (maximum) inclusive.

**Validates: Requirements 1.6, 9.1, 9.4**

### Property 4: Label Validation

*For any* input string, if the string length is between 1 and 50 characters (after trimming), it should be accepted as a valid segment label; otherwise it should be rejected.

**Validates: Requirements 2.2**

### Property 5: Color Format Validation

*For any* input string, if the string matches the hexadecimal color format (#RRGGBB or #RGB), it should be accepted as a valid segment color; otherwise it should be rejected.

**Validates: Requirements 2.3**

### Property 6: Configuration Persistence Round-Trip

*For any* valid wheel configuration with 2-20 segments, serializing the configuration to JSON, saving to localStorage, then loading and deserializing should produce an equivalent configuration with identical segment count, labels, and colors.

**Validates: Requirements 2.5, 2.6, 12.1, 12.4**

### Property 7: Button State During Spin

*For any* application state, while a spin is in progress, both the spin button and reset button should be disabled, and when the spin completes, both buttons should become enabled.

**Validates: Requirements 3.2, 6.5, 7.5**

### Property 8: Rotation Angle Bounds

*For any* spin event, the generated rotation angle should be greater than or equal to 1800 degrees (5 full rotations) and less than or equal to 3600 degrees (10 full rotations).

**Validates: Requirements 3.3, 4.3**

### Property 9: Spin Duration Bounds

*For any* spin animation, the actual duration from start to completion should be between 3000 milliseconds and 5000 milliseconds inclusive.

**Validates: Requirements 3.5**

### Property 10: Deceleration Behavior

*For any* spin animation, sampling the rotation angle at regular intervals should show that the rate of change (velocity) decreases monotonically over time, demonstrating deceleration.

**Validates: Requirements 4.1**

### Property 11: Winner Selection Fairness

*For any* wheel configuration with N segments, executing 1000 spins should result in each segment being selected between (1000/N - 50) and (1000/N + 50) times, demonstrating equal probability distribution within 2% tolerance.

**Validates: Requirements 5.2**

### Property 12: Winner Determination Idempotence

*For any* final rotation angle and segment count, calculating the winner segment multiple times should always return the same segment index, demonstrating deterministic winner calculation.

**Validates: Requirements 5.1, 5.3**

### Property 13: Result Display Completeness

*For any* completed spin, the application should display the winner segment label in the result area, apply visual highlighting to the winner segment, and maintain both the display and highlighting until the next spin event occurs.

**Validates: Requirements 6.1, 6.2, 6.3**

### Property 14: Reset Behavior Completeness

*For any* application state with a previous spin result, triggering reset should return the wheel rotation to 0 degrees, clear the result display, and remove all winner segment highlighting.

**Validates: Requirements 7.2, 7.3**

### Property 15: Sound Effect Playback

*For any* spin event when sound effects are enabled, a spinning sound should play at spin start and a completion sound should play at spin end; when sound effects are disabled, no sounds should play.

**Validates: Requirements 8.1, 8.2**

### Property 16: Sound Preference Persistence

*For any* sound preference setting (enabled or disabled), saving the preference to localStorage then loading it should restore the exact same preference value.

**Validates: Requirements 8.4**

### Property 17: Audio Error Graceful Degradation

*For any* audio loading failure, the application should continue to function normally with all spin, configuration, and reset operations working correctly, only without sound effects.

**Validates: Requirements 8.6**

### Property 18: Event Handler Support

*For any* user interaction, the application should correctly handle both mouse events (click, mousedown, mouseup) and touch events (touchstart, touchend), allowing operation on both desktop and mobile devices.

**Validates: Requirements 9.3**

### Property 19: Touch Scroll Prevention

*For any* touch interaction with the wheel or control buttons, the application should prevent default scroll behavior, ensuring the page doesn't scroll during wheel interaction on touch devices.

**Validates: Requirements 9.5**

### Property 20: Offline Operation

*For any* application operation after initial page load (spin, configuration update, reset), no network requests should be made, demonstrating complete offline functionality.

**Validates: Requirements 11.2, 11.4**

### Property 21: Invalid Configuration Handling

*For any* configuration data loaded from localStorage that is invalid (corrupted JSON, segment count outside 2-20 range, missing required fields), the application should reject the invalid configuration and load the default configuration with 8 segments.

**Validates: Requirements 12.5, 12.6**

### Property 22: Configuration Validation

*For any* configuration object, validation should accept configurations with 2-20 segments (inclusive) where each segment has a valid id, label (1-50 chars), and color (hex format), and reject all other configurations.

**Validates: Requirements 12.6**

## Error Handling

### localStorage Errors

**QuotaExceededError**:
- Catch when saving configuration or preferences
- Display user-friendly message: "Unable to save settings due to storage limits"
- Fall back to in-memory configuration for current session
- Log error to console for debugging

**localStorage Unavailable**:
- Detect on initialization using try-catch around localStorage access
- Display warning message: "Settings will not be saved (localStorage unavailable)"
- Continue operation with default configuration
- All features work except persistence

**Corrupted Data**:
- Validate configuration structure before applying
- Check JSON parse errors
- Verify segment count, labels, and colors
- Fall back to default configuration if validation fails
- Log validation errors to console

### Audio Loading Errors

**File Not Found**:
- Catch audio load errors in preload phase
- Set soundEnabled flag to false
- Update UI to show sound unavailable (grayed out toggle)
- Continue operation without sound effects
- Log error: "Audio files not found, continuing without sound"

**Autoplay Policy Blocked**:
- Catch play() promise rejection
- Silently fail for first interaction
- Retry on subsequent user interactions
- Don't block spin operation

**Unsupported Format**:
- Provide multiple audio formats (MP3, OGG, WAV)
- Browser selects supported format
- If none supported, disable sound gracefully

### Canvas/SVG Errors

**Canvas Not Supported**:
- Check for canvas support: `!!document.createElement('canvas').getContext`
- Fall back to SVG if canvas unavailable
- Display error if neither supported: "Browser not supported"

**Context Creation Failed**:
- Catch null context from getContext('2d')
- Attempt SVG fallback
- Display error message if both fail

**Rendering Errors**:
- Wrap render calls in try-catch
- Log errors to console
- Attempt re-render on next frame
- Display error message if persistent

### Configuration Validation Errors

**Invalid Segment Count**:
- Check: `segments.length >= 2 && segments.length <= 20`
- Reject and use default configuration
- Log: "Invalid segment count: {count}, using default"

**Invalid Segment Data**:
- Check each segment for required fields (id, label, color)
- Validate label length <= 50
- Validate color format: `/^#[0-9A-Fa-f]{6}$/`
- Reject entire configuration if any segment invalid
- Use default configuration

**Malformed JSON**:
- Catch JSON.parse() errors
- Log: "Failed to parse configuration, using default"
- Use default configuration

### Animation Errors

**requestAnimationFrame Not Available**:
- Check for rAF support on initialization
- Fall back to setTimeout with 16ms interval (60fps)
- Slightly degraded performance but functional

**Animation Stuck**:
- Implement timeout (max 10 seconds)
- Force completion if timeout reached
- Calculate winner based on target rotation
- Log warning: "Animation timeout, forcing completion"

### User Input Errors

**Invalid Color Input**:
- Validate on input change
- Show inline error message
- Prevent saving until corrected
- Provide color picker as alternative

**Empty Label**:
- Validate on input change
- Show error: "Label cannot be empty"
- Prevent saving until corrected

**Label Too Long**:
- Validate on input change
- Show error: "Label must be 50 characters or less"
- Truncate or prevent additional input

## Testing Strategy

### Overview

The testing strategy employs a dual approach combining unit tests for specific examples and edge cases with property-based tests for universal correctness guarantees. This comprehensive approach ensures both concrete scenarios work correctly and general properties hold across all possible inputs.

### Unit Testing

**Purpose**: Verify specific examples, edge cases, integration points, and error conditions.

**Framework**: Jest or Mocha with Chai (or any standard JavaScript testing framework)

**Focus Areas**:

1. **Specific Examples**:
   - Test wheel with exactly 8 segments (default configuration)
   - Test spin with specific rotation angle (e.g., 2000 degrees)
   - Test winner calculation with known angles
   - Test configuration with specific segment data

2. **Edge Cases**:
   - Minimum segment count (2 segments)
   - Maximum segment count (20 segments)
   - Viewport width exactly 768px (responsive breakpoint)
   - Minimum wheel diameter (200px)
   - Maximum wheel diameter (600px)
   - Minimum viewport width (320px)
   - Maximum viewport width (2560px)
   - Empty localStorage
   - Corrupted localStorage data
   - Audio files missing
   - Label exactly 50 characters
   - Label with special characters

3. **Integration Points**:
   - AppController initialization sequence
   - Communication between AppController and WheelRenderer
   - Communication between AppController and SpinController
   - localStorage save and load operations
   - Event listener setup and cleanup

4. **Error Conditions**:
   - localStorage QuotaExceededError
   - localStorage unavailable
   - Audio loading failure
   - Invalid configuration data
   - Canvas context creation failure
   - JSON parse errors

**Example Unit Tests**:

```javascript
describe('WheelRenderer', () => {
  test('renders wheel with 8 segments', () => {
    const segments = createDefaultSegments(8);
    renderer.render(segments, 0);
    expect(getRenderedSegmentCount()).toBe(8);
  });
  
  test('handles minimum segment count', () => {
    const segments = createDefaultSegments(2);
    renderer.render(segments, 0);
    expect(getRenderedSegmentCount()).toBe(2);
  });
  
  test('handles maximum segment count', () => {
    const segments = createDefaultSegments(20);
    renderer.render(segments, 0);
    expect(getRenderedSegmentCount()).toBe(20);
  });
});

describe('Configuration Validation', () => {
  test('accepts valid configuration', () => {
    const config = createValidConfig(5);
    expect(validateConfiguration(config)).toBe(true);
  });
  
  test('rejects configuration with too few segments', () => {
    const config = createValidConfig(1);
    expect(validateConfiguration(config)).toBe(false);
  });
  
  test('rejects configuration with too many segments', () => {
    const config = createValidConfig(21);
    expect(validateConfiguration(config)).toBe(false);
  });
});
```

### Property-Based Testing

**Purpose**: Verify universal properties hold across all valid inputs through randomized testing.

**Framework**: fast-check (JavaScript property-based testing library)

**Configuration**: Minimum 100 iterations per property test to ensure comprehensive input coverage.

**Tagging Convention**: Each property test must include a comment tag referencing the design document property:
```javascript
// Feature: wheel-spinner-game, Property 1: Equal Angle Distribution
```

**Focus Areas**:

1. **Mathematical Invariants**:
   - Angle distribution sums to 360 degrees
   - Diameter stays within bounds
   - Rotation angles within specified ranges
   - Winner calculation determinism

2. **Round-Trip Properties**:
   - Configuration serialization/deserialization
   - Sound preference persistence
   - localStorage save/load operations

3. **Statistical Properties**:
   - Winner selection fairness across many spins
   - Equal probability distribution

4. **State Invariants**:
   - Button states during different application states
   - Result display persistence
   - Reset behavior completeness

5. **Input Validation**:
   - Label length validation
   - Color format validation
   - Configuration validation

**Property Test Implementation Examples**:

```javascript
const fc = require('fast-check');

// Feature: wheel-spinner-game, Property 1: Equal Angle Distribution
describe('Property: Equal Angle Distribution', () => {
  test('segment angles sum to 360 degrees', () => {
    fc.assert(
      fc.property(
        fc.integer({ min: 2, max: 20 }), // Random segment count
        (segmentCount) => {
          const segmentAngle = 360 / segmentCount;
          const totalAngle = segmentAngle * segmentCount;
          const tolerance = 0.1;
          
          expect(Math.abs(totalAngle - 360)).toBeLessThan(tolerance);
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: wheel-spinner-game, Property 3: Diameter Bounds Invariant
describe('Property: Diameter Bounds Invariant', () => {
  test('wheel diameter stays within bounds for all viewports', () => {
    fc.assert(
      fc.property(
        fc.integer({ min: 320, max: 2560 }), // Random viewport width
        fc.integer({ min: 200, max: 1440 }), // Random viewport height
        (width, height) => {
          const diameter = calculateDiameter(width, height);
          
          expect(diameter).toBeGreaterThanOrEqual(200);
          expect(diameter).toBeLessThanOrEqual(600);
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: wheel-spinner-game, Property 6: Configuration Persistence Round-Trip
describe('Property: Configuration Persistence Round-Trip', () => {
  test('save then load restores configuration', () => {
    fc.assert(
      fc.property(
        fc.array(
          fc.record({
            id: fc.string(),
            label: fc.string({ minLength: 1, maxLength: 50 }),
            color: fc.hexaString({ minLength: 6, maxLength: 6 }).map(s => '#' + s)
          }),
          { minLength: 2, maxLength: 20 }
        ),
        (segments) => {
          const config = { segments, version: 1, timestamp: Date.now() };
          
          // Save to localStorage
          const json = JSON.stringify(config);
          localStorage.setItem('wheelSpinnerConfig', json);
          
          // Load from localStorage
          const loaded = JSON.parse(localStorage.getItem('wheelSpinnerConfig'));
          
          // Verify equivalence
          expect(loaded.segments.length).toBe(config.segments.length);
          loaded.segments.forEach((seg, i) => {
            expect(seg.label).toBe(config.segments[i].label);
            expect(seg.color).toBe(config.segments[i].color);
          });
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: wheel-spinner-game, Property 8: Rotation Angle Bounds
describe('Property: Rotation Angle Bounds', () => {
  test('generated rotation angles within bounds', () => {
    fc.assert(
      fc.property(
        fc.constant(null), // No input needed, testing random generation
        () => {
          const rotation = generateRandomRotation();
          
          expect(rotation).toBeGreaterThanOrEqual(1800);
          expect(rotation).toBeLessThanOrEqual(3600);
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: wheel-spinner-game, Property 11: Winner Selection Fairness
describe('Property: Winner Selection Fairness', () => {
  test('each segment selected with equal probability', () => {
    fc.assert(
      fc.property(
        fc.integer({ min: 2, max: 20 }), // Random segment count
        (segmentCount) => {
          const spinCount = 1000;
          const results = new Array(segmentCount).fill(0);
          
          // Run 1000 spins
          for (let i = 0; i < spinCount; i++) {
            const rotation = generateRandomRotation();
            const winner = calculateWinner(rotation, segmentCount);
            results[winner]++;
          }
          
          // Check each segment within tolerance
          const expected = spinCount / segmentCount;
          const tolerance = 50;
          
          results.forEach(count => {
            expect(count).toBeGreaterThanOrEqual(expected - tolerance);
            expect(count).toBeLessThanOrEqual(expected + tolerance);
          });
        }
      ),
      { numRuns: 10 } // Fewer runs since each run does 1000 spins
    );
  });
});

// Feature: wheel-spinner-game, Property 12: Winner Determination Idempotence
describe('Property: Winner Determination Idempotence', () => {
  test('calculating winner multiple times returns same result', () => {
    fc.assert(
      fc.property(
        fc.float({ min: 0, max: 10000 }), // Random rotation angle
        fc.integer({ min: 2, max: 20 }),   // Random segment count
        (rotation, segmentCount) => {
          const winner1 = calculateWinner(rotation, segmentCount);
          const winner2 = calculateWinner(rotation, segmentCount);
          const winner3 = calculateWinner(rotation, segmentCount);
          
          expect(winner1).toBe(winner2);
          expect(winner2).toBe(winner3);
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: wheel-spinner-game, Property 22: Configuration Validation
describe('Property: Configuration Validation', () => {
  test('validates configuration correctly', () => {
    fc.assert(
      fc.property(
        fc.array(
          fc.record({
            id: fc.string({ minLength: 1 }),
            label: fc.string({ minLength: 1, maxLength: 50 }),
            color: fc.hexaString({ minLength: 6, maxLength: 6 }).map(s => '#' + s)
          }),
          { minLength: 2, maxLength: 20 }
        ),
        (segments) => {
          const config = { segments, version: 1 };
          
          // Valid configuration should pass
          expect(validateConfiguration(config)).toBe(true);
        }
      ),
      { numRuns: 100 }
    );
  });
  
  test('rejects invalid configurations', () => {
    fc.assert(
      fc.property(
        fc.oneof(
          // Too few segments
          fc.array(fc.anything(), { maxLength: 1 }).map(segments => ({ segments })),
          // Too many segments
          fc.array(fc.anything(), { minLength: 21 }).map(segments => ({ segments })),
          // Invalid segment structure
          fc.constant({ segments: [{ invalid: true }] })
        ),
        (config) => {
          expect(validateConfiguration(config)).toBe(false);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Test Organization

```
tests/
├── unit/
│   ├── wheel-renderer.test.js
│   ├── spin-controller.test.js
│   ├── app-controller.test.js
│   ├── configuration.test.js
│   └── utils.test.js
├── property/
│   ├── angle-distribution.property.test.js
│   ├── diameter-bounds.property.test.js
│   ├── rotation-bounds.property.test.js
│   ├── winner-fairness.property.test.js
│   ├── configuration-roundtrip.property.test.js
│   └── validation.property.test.js
└── integration/
    ├── full-spin-cycle.test.js
    ├── configuration-persistence.test.js
    └── error-handling.test.js
```

### Testing Guidelines

1. **Unit tests** should be fast (<10ms each) and test specific scenarios
2. **Property tests** should run minimum 100 iterations to catch edge cases
3. **Integration tests** should test complete workflows end-to-end
4. All tests should be deterministic (use seeded random for property tests when needed)
5. Mock browser APIs (localStorage, requestAnimationFrame, Audio) in tests
6. Use test doubles for Canvas/SVG rendering in unit tests
7. Measure code coverage (target: >80% for critical paths)
8. Run tests in CI/CD pipeline before deployment

### Manual Testing Checklist

While automated tests cover most functionality, manual testing should verify:

- Visual appearance across different browsers
- Animation smoothness and feel
- Touch interactions on actual mobile devices
- Sound effect quality and timing
- Responsive behavior at various screen sizes
- Accessibility with screen readers
- Performance on low-end devices

### Test Data Generators

Create reusable generators for test data:

```javascript
// Generate valid segment
function createSegment(label, color) {
  return {
    id: `seg-${Math.random().toString(36).substr(2, 9)}`,
    label: label || `Segment ${Math.random()}`,
    color: color || `#${Math.floor(Math.random()*16777215).toString(16)}`
  };
}

// Generate valid configuration
function createValidConfig(segmentCount) {
  const segments = [];
  for (let i = 0; i < segmentCount; i++) {
    segments.push(createSegment(`Prize ${i + 1}`));
  }
  return {
    segments,
    version: 1,
    timestamp: Date.now()
  };
}

// Generate random rotation in valid range
function generateTestRotation() {
  return Math.random() * (3600 - 1800) + 1800;
}
```

### Continuous Integration

- Run all unit tests on every commit
- Run property tests on every pull request
- Run integration tests before merge to main
- Generate coverage reports
- Fail build if coverage drops below threshold
- Run tests across multiple browsers using Playwright or Selenium
