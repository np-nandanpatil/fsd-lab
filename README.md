# FSD Lab

A comprehensive Full Stack Development (FSD) laboratory project containing various web development exercises and applications built with HTML, CSS, JavaScript, and React.js.

## Description

This repository contains a collection of 8 programming exercises demonstrating fundamental to advanced web development concepts. The projects range from basic HTML/CSS/JavaScript implementations to modern React applications with state management and component-based architecture.

## Project Structure

```
fsd-lab/
├── Pgm01/                  # Basic HTML page
├── Pgm02/                  # Interactive form with JavaScript
├── Pgm03/                  # Chat interface application
├── Pgm06/                  # Static HTML page
├── Pgm07/                  # Static HTML page
├── calculator-app-pgm4/    # React Calculator (Vite)
├── login-app-pgm8/        # React Login Form (CRA)
└── voting-app-pgm5/       # React Voting Application (CRA)
```

## Features

### HTML/CSS/JavaScript Programs (Pgm01-03, 06-07)
- **Program 02**: Interactive form validation with JavaScript
  - Welcome message alerts
  - Form submission handling
  - Dynamic message display
- **Program 03**: Real-time chat interface
  - Message sending functionality
  - Auto-scrolling chat box
  - Dynamic DOM manipulation

### React Applications

#### Calculator App (Program 4)
- Built with **Vite + React**
- Features:
  - Basic arithmetic operations (+, -, *, /)
  - Clear functionality
  - Error handling for invalid expressions
  - Grid-based button layout
  - Real-time calculation display

#### Voting App (Program 5)
- Built with **Create React App**
- Features:
  - Multi-candidate voting system
  - Vote counting and display
  - Single vote per session restriction
  - State management with React hooks
  - Pre-populated candidates (Rama, Krishna, Sita)

#### Login App (Program 8)
- Built with **Create React App**
- Features:
  - Email/password authentication
  - Form validation
  - Hardcoded credentials for demonstration
  - Success/error message handling
  - Controlled components

## Tech Stack

### Frontend Technologies
- **HTML5** - Markup structure
- **CSS3** - Styling and layout
- **JavaScript (ES6+)** - Client-side functionality
- **React.js (v19.1.0)** - Component-based UI library
- **React DOM** - React rendering

### Build Tools & Development
- **Vite** - Fast build tool for calculator app
- **Create React App** - React application boilerplate
- **ESLint** - Code linting and quality
- **React Scripts** - Development and build scripts

### Testing
- **Jest** - JavaScript testing framework
- **React Testing Library** - React component testing
- **Web Vitals** - Performance monitoring

## Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Setup Instructions

1. **Clone the repository:**
```bash
git clone <repository-url>
cd fsd-lab
```

2. **For HTML/CSS/JavaScript programs (Pgm01-03, 06-07):**
```bash
# Simply open the index.html files in your browser
# No additional setup required
```

3. **For React Applications:**

#### Calculator App (Program 4):
```bash
cd calculator-app-pgm4
npm install
npm run dev
```

#### Voting App (Program 5):
```bash
cd voting-app-pgm5
npm install
npm start
```

#### Login App (Program 8):
```bash
cd login-app-pgm8
npm install
npm start
```

## Usage Examples

### Calculator App
```bash
# Development
cd calculator-app-pgm4
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run ESLint
npm run preview      # Preview production build
```

### Voting App
```bash
cd voting-app-pgm5
npm start           # Start development server (port 3000)
npm test            # Run tests
npm run build       # Build for production
```

### Login App
- **Demo Credentials:**
  - Email: `nandan@gmail.com`
  - Password: `123456`

```bash
cd login-app-pgm8
npm start           # Start development server
npm test            # Run tests
npm run build       # Build for production
```

## Key Implementation Details

### React State Management
- **useState Hook**: Used across all React apps for state management
- **Controlled Components**: Form inputs controlled by React state
- **Event Handling**: Proper event handling with preventDefault()

### JavaScript Features
- **ES6+ Syntax**: Arrow functions, destructuring, template literals
- **DOM Manipulation**: Dynamic content updates and event listeners
- **Error Handling**: Try-catch blocks for safe expression evaluation

### Code Quality
- **ESLint Configuration**: Custom rules for React development
- **Component Structure**: Functional components with hooks
- **Inline Styling**: CSS-in-JS approach for calculator app

## Development Commands

```bash
# Install dependencies for all React apps
npm install

# Start development servers
npm start       # For CRA apps (ports 3000+)
npm run dev     # For Vite apps

# Build for production
npm run build

# Run tests
npm test

# Lint code
npm run lint    # Available in calculator app
```

## Browser Compatibility

- Modern browsers supporting ES6+
- React 19.x compatible browsers
- No Internet Explorer support

## Contributing

This is an educational project for Full Stack Development lab exercises. Each program demonstrates specific web development concepts and technologies.

---

**Note**: This project is designed for educational purposes and demonstrates various web development concepts from basic DOM manipulation to modern React application development.