# Implementation Plan: Wheel Spinner Game

## Overview

This plan implements a client-side wheel spinner game using vanilla JavaScript (ES6+), HTML5 Canvas, and CSS3. The implementation follows a modular architecture with three core components: WheelRenderer for visual presentation, SpinController for animation physics, and AppController for coordination. The approach emphasizes incremental development with early validation through property-based tests using fast-check.

## Tasks

- [x] 1. Set up project structure and dependencies
  - Create directory structure: css/, js/, assets/sounds/, tests/unit/, tests/property/, tests/integration/
  - Create index.html with canvas element and control buttons
  - Create package.json with fast-check and testing framework (Jest or Mocha)
  - Add .gitignore for node_modules
  - _Requirements: 11.1_

- [ ] 2. Implement core data models and validation
  - [ ] 2.1 Create configuration validation functions
    - Implement validateConfiguration() with segment count, label length, and color format checks
    - Implement helper validators: isValidLabel(), isValidColor(), isValidSegmentCount()
    - _Requirements: 2.1, 2.2, 2.3, 12.6_

  - [ ]* 2.2 Write property test for configuration validation
    - **Property 22: Configuration Validation**
    - **Validates: Requirements 12.6**

  - [ ] 2.3 Create default configuration generator
    - Implement getDefaultConfiguration() returning 8-segment config
    - _Requirements: 12.5_

  - [ ]* 2.4 Write unit tests for validation edge cases
    - Test minimum/maximum segment counts (2, 20)
    - Test label length boundaries (1, 50 characters)
    - Test color format variations (#RGB, #RRGGBB)
    - _Requirements: 2.1, 2.2, 2.3_

- [ ] 3. Implement WheelRenderer component
  - [ ] 3.1 Create WheelRenderer class with canvas initialization
    - Implement constructor accepting canvas element and options
    - Implement getDiameter() and calculateDiameter() for responsive sizing
    - _Requirements: 1.1, 1.5, 1.6, 9.1, 9.4_

  - [ ]* 3.2 Write property test for diameter bounds
    - **Property 3: Diameter Bounds Invariant**
    - **Validates: Requirements 1.6, 9.1, 9.4**

  - [ ] 3.3 Implement segment rendering methods
    - Implement calculateSegmentAngles() for angle distribution
    - Implement drawSegment() for individual segment rendering with color and border
    - Implement drawLabel() for text rendering on segments
    - _Requirements: 1.2, 1.3_

  - [ ]* 3.4 Write property test for angle distribution
    - **Property 1: Equal Angle Distribution**
    - **Validates: Requirements 1.2**

  - [ ] 3.5 Implement main render() method and pointer
    - Implement render() method coordinating full wheel draw
    - Implement drawPointer() for fixed position indicator
    - _Requirements: 1.1, 1.3, 1.4_

  - [ ]* 3.6 Write property test for complete segment rendering
    - **Property 2: Complete Segment Rendering**
    - **Validates: Requirements 1.1, 1.3**

  - [ ] 3.7 Implement winner highlighting methods
    - Implement highlightWinner() to visually mark winning segment
    - Implement clearHighlight() to remove highlighting
    - _Requirements: 6.2, 7.3_

  - [ ]* 3.8 Write unit tests for WheelRenderer
    - Test rendering with 2, 8, and 20 segments
    - Test highlight and clear operations
    - _Requirements: 1.1, 1.2, 1.3, 6.2_

- [ ] 4. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement SpinController component
  - [ ] 5.1 Create SpinController class with random generation
    - Implement constructor with options
    - Implement generateRandomRotation() for 1800-3600 degree range
    - Implement generateSpinDuration() for 3000-5000ms range
    - _Requirements: 3.3, 3.5, 4.3_

  - [ ]* 5.2 Write property test for rotation angle bounds
    - **Property 8: Rotation Angle Bounds**
    - **Validates: Requirements 3.3, 4.3**

  - [ ]* 5.3 Write property test for spin duration bounds
    - **Property 9: Spin Duration Bounds**
    - **Validates: Requirements 3.5**

  - [ ] 5.4 Implement easing function
    - Implement cubicEaseOut() for deceleration curve
    - _Requirements: 4.1, 4.5_

  - [ ]* 5.5 Write property test for deceleration behavior
    - **Property 10: Deceleration Behavior**
    - **Validates: Requirements 4.1**

  - [ ] 5.6 Implement animation loop with requestAnimationFrame
    - Implement startSpin() with animation frame callbacks
    - Implement animate() internal method for frame updates
    - Implement stopSpin() and isSpinning() state methods
    - _Requirements: 3.4, 4.2, 4.4_

  - [ ]* 5.7 Write unit tests for animation timing
    - Test animation completes within duration bounds
    - Test frame rate consistency
    - _Requirements: 4.2, 4.4_

  - [ ] 5.8 Implement winner calculation algorithm
    - Implement calculateWinner() with angle normalization and segment determination
    - Implement normalizeAngle() helper
    - _Requirements: 5.1, 5.3, 5.4_

  - [ ]* 5.9 Write property test for winner determination idempotence
    - **Property 12: Winner Determination Idempotence**
    - **Validates: Requirements 5.1, 5.3**

  - [ ]* 5.10 Write property test for winner selection fairness
    - **Property 11: Winner Selection Fairness**
    - **Validates: Requirements 5.2**

  - [ ]* 5.11 Write unit tests for winner calculation
    - Test specific rotation angles and expected winners
    - Test edge cases (0°, 360°, boundary angles)
    - _Requirements: 5.1, 5.3, 5.4_

- [ ] 6. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Implement localStorage persistence
  - [ ] 7.1 Create configuration persistence functions
    - Implement saveConfiguration() with JSON serialization and error handling
    - Implement loadConfiguration() with JSON parsing and validation
    - Handle QuotaExceededError and localStorage unavailable scenarios
    - _Requirements: 2.5, 2.6, 12.1, 12.2, 12.3, 12.4_

  - [ ]* 7.2 Write property test for configuration round-trip
    - **Property 6: Configuration Persistence Round-Trip**
    - **Validates: Requirements 2.5, 2.6, 12.1, 12.4**

  - [ ] 7.3 Create sound preference persistence functions
    - Implement saveSoundPreference() and loadSoundPreference()
    - _Requirements: 8.4_

  - [ ]* 7.4 Write property test for sound preference persistence
    - **Property 16: Sound Preference Persistence**
    - **Validates: Requirements 8.4**

  - [ ]* 7.5 Write unit tests for localStorage error handling
    - Test QuotaExceededError handling
    - Test corrupted data handling
    - Test localStorage unavailable scenario
    - _Requirements: 12.5_

- [ ] 8. Implement AppController component
  - [ ] 8.1 Create AppController class with initialization
    - Implement constructor and init() method
    - Initialize WheelRenderer and SpinController instances
    - Load configuration from localStorage or use defaults
    - Setup initial state (IDLE)
    - _Requirements: 2.6, 12.3, 12.4, 12.5_

  - [ ] 8.2 Implement spin() method
    - Disable spin and reset buttons during spin
    - Call SpinController.startSpin() with frame and completion callbacks
    - Update wheel rotation on each frame via WheelRenderer
    - Update state to SPINNING
    - _Requirements: 3.1, 3.2, 3.4, 4.4_

  - [ ]* 8.3 Write property test for button state during spin
    - **Property 7: Button State During Spin**
    - **Validates: Requirements 3.2, 6.5, 7.5**

  - [ ] 8.4 Implement spin completion handler
    - Highlight winner segment via WheelRenderer
    - Display winner label in result area
    - Re-enable spin and reset buttons
    - Update state to SHOWING_RESULT
    - _Requirements: 5.4, 6.1, 6.2, 6.3, 6.4, 6.5_

  - [ ]* 8.5 Write property test for result display completeness
    - **Property 13: Result Display Completeness**
    - **Validates: Requirements 6.1, 6.2, 6.3**

  - [ ] 8.6 Implement reset() method
    - Return wheel to 0 degrees rotation
    - Clear result display
    - Clear winner highlighting via WheelRenderer
    - Update state to IDLE
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

  - [ ]* 8.7 Write property test for reset behavior completeness
    - **Property 14: Reset Behavior Completeness**
    - **Validates: Requirements 7.2, 7.3**

  - [ ] 8.8 Implement updateConfiguration() method
    - Validate new configuration
    - Update WheelRenderer with new segments
    - Save to localStorage
    - Ensure update completes within 100ms
    - _Requirements: 2.4, 2.5_

  - [ ]* 8.9 Write unit tests for configuration updates
    - Test configuration update flow
    - Test update timing (< 100ms)
    - _Requirements: 2.4, 2.5_

- [ ] 9. Implement sound effects system
  - [ ] 9.1 Create audio management functions
    - Implement preloadAudio() with error handling for missing files
    - Implement playSound() with autoplay policy handling
    - Implement toggleSound() for user preference
    - Handle audio loading failures gracefully
    - _Requirements: 8.1, 8.2, 8.3, 8.5, 8.6_

  - [ ]* 9.2 Write property test for sound effect playback
    - **Property 15: Sound Effect Playback**
    - **Validates: Requirements 8.1, 8.2**

  - [ ]* 9.3 Write property test for audio error graceful degradation
    - **Property 17: Audio Error Graceful Degradation**
    - **Validates: Requirements 8.6**

  - [ ] 9.4 Integrate sound effects into spin lifecycle
    - Play spinning sound on spin start (if enabled)
    - Play completion sound on spin end (if enabled)
    - _Requirements: 8.1, 8.2_

  - [ ]* 9.5 Write unit tests for sound integration
    - Test sound plays when enabled
    - Test sound doesn't play when disabled
    - Test graceful degradation on audio errors
    - _Requirements: 8.1, 8.2, 8.6_

- [ ] 10. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 11. Implement responsive design and event handling
  - [ ] 11.1 Create responsive sizing logic
    - Implement viewport resize observer
    - Call WheelRenderer.updateSize() on resize with debouncing (250ms)
    - _Requirements: 9.1, 9.4_

  - [ ] 11.2 Implement event handlers for user interactions
    - Setup mouse event listeners (click, mousedown, mouseup) for desktop
    - Setup touch event listeners (touchstart, touchend) for mobile
    - Implement touch scroll prevention during wheel interaction
    - Ensure button touch targets are minimum 44x44 pixels on mobile
    - _Requirements: 9.2, 9.3, 9.5_

  - [ ]* 11.3 Write property test for event handler support
    - **Property 18: Event Handler Support**
    - **Validates: Requirements 9.3**

  - [ ]* 11.4 Write property test for touch scroll prevention
    - **Property 19: Touch Scroll Prevention**
    - **Validates: Requirements 9.5**

  - [ ]* 11.5 Write unit tests for responsive behavior
    - Test resize handling
    - Test mobile vs desktop event routing
    - Test touch target sizes
    - _Requirements: 9.1, 9.2, 9.3, 9.5_

- [ ] 12. Implement configuration panel UI
  - [ ] 12.1 Create HTML structure for configuration panel
    - Add form elements for segment management
    - Add inputs for label and color per segment
    - Add buttons for add/remove segments
    - _Requirements: 2.1, 2.2, 2.3_

  - [ ] 12.2 Implement configuration panel event handlers
    - Handle add segment button (enforce max 20)
    - Handle remove segment button (enforce min 2)
    - Handle label input with validation (max 50 chars)
    - Handle color input with validation (hex format)
    - Call AppController.updateConfiguration() on changes
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ]* 12.3 Write property test for label validation
    - **Property 4: Label Validation**
    - **Validates: Requirements 2.2**

  - [ ]* 12.4 Write property test for color format validation
    - **Property 5: Color Format Validation**
    - **Validates: Requirements 2.3**

  - [ ]* 12.5 Write property test for segment count preservation
    - **Property 7: Segment Count Preservation**
    - **Validates: Requirements 2.1**

  - [ ]* 12.6 Write unit tests for configuration panel
    - Test add/remove segment operations
    - Test validation feedback display
    - Test real-time preview updates
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 13. Implement CSS styling
  - [ ] 13.1 Create base styles in css/style.css
    - Style page layout and container
    - Style canvas element
    - Style control buttons (spin, reset, sound toggle)
    - Style result display area
    - _Requirements: 9.1_

  - [ ] 13.2 Create responsive styles
    - Add media query for mobile (<768px)
    - Adjust button sizes for touch targets (44x44px minimum)
    - Adjust layout for small screens
    - _Requirements: 9.2, 9.4_

  - [ ] 13.3 Create configuration panel styles
    - Style form elements
    - Style add/remove buttons
    - Style validation error messages
    - _Requirements: 2.2, 2.3_

- [ ] 14. Implement offline operation verification
  - [ ]* 14.1 Write property test for offline operation
    - **Property 20: Offline Operation**
    - **Validates: Requirements 11.2, 11.4**

  - [ ]* 14.2 Write unit tests for no network requests
    - Test spin operation makes no network calls
    - Test configuration update makes no network calls
    - Test reset operation makes no network calls
    - _Requirements: 11.2_

- [ ] 15. Add placeholder sound effect files
  - [ ] 15.1 Create placeholder audio files
    - Add assets/sounds/spin.mp3 (can be silent or simple tone)
    - Add assets/sounds/complete.mp3 (can be silent or simple tone)
    - Document where to replace with actual sound effects
    - _Requirements: 8.1, 8.2, 11.3_

- [ ] 16. Integration and final wiring
  - [ ] 16.1 Wire all components together in app.js
    - Initialize AppController on DOMContentLoaded
    - Connect all event listeners
    - Setup error handlers for all components
    - Add console logging for debugging
    - _Requirements: All_

  - [ ]* 16.2 Write integration tests for complete workflows
    - Test full spin cycle (spin → animate → result → reset)
    - Test configuration change → save → reload → restore
    - Test error scenarios (localStorage full, audio missing)
    - _Requirements: All_

  - [ ] 16.3 Add localStorage unavailable message
    - Display warning if localStorage is unavailable
    - Ensure app continues to function
    - _Requirements: 11.5, 12.5_

- [ ] 17. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Property tests use fast-check with minimum 100 iterations
- All property tests include comment tags: `// Feature: wheel-spinner-game, Property N: [Property Name]`
- Unit tests focus on specific examples and edge cases
- Integration tests verify complete workflows
- The implementation uses vanilla JavaScript (ES6+) with no external frameworks
- Canvas API is used for rendering (SVG fallback can be added later if needed)
- Sound effects are optional and degrade gracefully if unavailable
- localStorage persistence is optional and degrades gracefully if unavailable
