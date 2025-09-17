# React Theme Switcher

A simple React application demonstrating theme switching functionality using React Context.

[Demo](video1034681893.mp4.gif)

## Features

- Light/Dark theme toggle
- Context for state management
- Clean component architecture
- Responsive theme styling



## Project Structure

```
├── index.html          # Main HTML file
├── index.jsx           # React app entry point
├── style.css           # Theme styles
├── App.jsx             # Main app component with theme context
├── Header.jsx          # Header component displaying current theme
└── Button.jsx          # Theme toggle button component
```

## Components

- **App.jsx**: Root component that provides theme context to all child components
- **Header.jsx**: Displays the current theme name
- **Button.jsx**: Toggle button to switch between light and dark themes
- **ThemeContext**: React context for sharing theme state across components

## Gettin Started

### Prerequisites
- Modern web browser
- Local development server (e.g., Live Server, Vite, or similar)

### Installation & Running

1. Clone or download the project files
2. Serve the files using a local development server
3. Open `index.html` in your browser

**Note**: Make sure your development environment supports JSX compilation, or use a bundler like Vite, Webpack, or Parcel.

### Quick Fix for JSX Error
If you encounter a JSX syntax error, rename `index.js` to `index.jsx` and update the script tag in `index.html`:

```html
<script src="index.jsx" type="module"></script>
```

## How It Works

1. The `App` component creates a theme context with light/dark state
2. The context provider wraps all child components
3. `Header` and `Button` components consume the context using `useContext`
4. Clicking the button toggles between light and dark themes
5. CSS classes are applied based on the current theme state

## Technologies Used

- React 18
- React Context API
- JSX
- CSS for styling

## Customization

To add more themes or modify styling:
1. Update the theme toggle logic in `App.jsx`
2. Add corresponding CSS classes in `style.css`
3. Components will automatically use the new theme classes