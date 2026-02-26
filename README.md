# Wheel Spinner Game

An interactive web-based wheel spinner game with realistic physics-based animation, built with vanilla JavaScript, HTML5 Canvas, and CSS3.

## Features

- Customizable wheel with 2-20 segments
- Realistic spin physics with smooth 60fps animation
- Fair random winner selection
- Configuration persistence using localStorage
- Optional sound effects
- Responsive design (mobile and desktop)
- Offline-first operation
- Cross-browser compatible

## Project Structure

```
wheel-spinner-game/
├── index.html              # Main HTML structure
├── css/
│   └── style.css          # All styling and layout
├── js/
│   ├── wheel.js           # WheelRenderer class
│   ├── spinner.js         # SpinController class
│   └── app.js             # AppController class and initialization
├── assets/
│   └── sounds/            # Sound effect files
├── tests/
│   ├── unit/              # Unit tests
│   ├── property/          # Property-based tests
│   └── integration/       # Integration tests
├── package.json           # Dependencies and scripts
└── README.md             # This file
```

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Open `index.html` in a web browser to run the application.

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage
```

## Testing

The project uses a dual testing approach:

- **Unit Tests**: Verify specific examples and edge cases using Jest
- **Property-Based Tests**: Verify universal properties using fast-check
- **Integration Tests**: Test complete workflows end-to-end

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

MIT
