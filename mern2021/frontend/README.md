# digiKIT Frontend

React frontend for the digiKIT e-commerce website built with the MERN stack.

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- yarn package manager

### Installation

```bash
yarn install
```

### Development

```bash
yarn start
```

Runs the app in development mode at [http://localhost:3000](http://localhost:3000).

### Build

```bash
yarn build
```

Builds the app for production in the `build` folder.

### Testing

```bash
yarn test
```

Launches the test runner in interactive watch mode.

### Storybook

```bash
yarn storybook
```

Launches Storybook for component development at [http://localhost:6006](http://localhost:6006).

## 🛠️ Tech Stack

- **React 17** - UI library
- **Redux Toolkit** - State management
- **React Router DOM** - Client-side routing
- **Styled Components** - CSS-in-JS styling
- **SCSS** - Additional styling support
- **Storybook** - Component development environment

## 📁 Project Structure

```
src/
├── app/              # App configuration and routing
├── components/       # Reusable UI components
├── pages/           # Page components
├── slices/          # Redux slices
├── styles/          # Global styles and constants
└── utils/           # Utility functions
```

## 🔧 Available Scripts

- `yarn start` - Start development server
- `yarn build` - Build for production
- `yarn test` - Run tests
- `yarn storybook` - Start Storybook
- `yarn build-storybook` - Build Storybook

## 📱 Features

- Product browsing and search
- Shopping cart management
- User authentication
- Checkout process
- Responsive design
- Component library with Storybook

## 🔗 Backend Connection

This frontend connects to the Express.js backend running on port 5000. Make sure the backend is running before starting the frontend.
