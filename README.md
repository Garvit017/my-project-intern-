# React Components Library

This project contains reusable React components built with TypeScript and styled-components. The components are documented using Storybook.

## Components

### InputField

A flexible input component with various states, variants, and sizes.

**Features:**
- Text input with label, placeholder, helper text, error message
- States: disabled, invalid, loading
- Variants: filled, outlined, ghost
- Sizes: small, medium, large
- Optional: clear button, password toggle
- Support for light & dark theme

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

```bash
# Install dependencies
npm install
```

### Development

```bash
# Run development server
npm run dev

# Run Storybook
npm run storybook
```

### Build

```bash
# Build for production
npm run build

# Build Storybook
npm run build-storybook
```

## Project Structure

```
/
├── .storybook/          # Storybook configuration
├── src/
│   ├── components/      # Reusable components
│   │   ├── InputField/  # InputField component
│   │   │   ├── InputField.tsx
│   │   │   ├── InputField.styles.ts
│   │   │   ├── InputField.stories.tsx
│   │   │   └── index.ts
│   ├── App.tsx         # Main application component
│   ├── main.tsx        # Entry point
│   └── index.css       # Global styles
├── package.json        # Dependencies and scripts
└── tsconfig.json       # TypeScript configuration
```

## Technologies Used

- React
- TypeScript
- styled-components
- Storybook
- Vite