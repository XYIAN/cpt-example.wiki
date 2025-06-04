# Theming System

## Overview
The application uses a combination of PrimeReact theming, TailwindCSS, and custom CSS to create a cohesive and customizable visual experience.

## Theme Architecture

```typescript
// Theme structure
interface ThemeConfig {
  backgroundImage: string;
  isDarkMode: boolean;
  primaryColor: string;
  accentColor: string;
}
```

## Theme Components

### 1. PrimeReact Theme
```typescript
// src/app/layout.tsx
<PrimeReactProvider>
  <ThemeProvider>
    {/* Application content */}
  </ThemeProvider>
</PrimeReactProvider>
```

### 2. Custom Theme Context
```typescript
// src/contexts/ThemeContext.tsx
export const ThemeContext = createContext<ThemeContextType>({
  isDarkMode: true,
  toggleTheme: () => {},
  backgroundImage: '/default-bg.jpg',
  setBackgroundImage: () => {},
});
```

## Customization Options

### 1. Color Scheme
```css
:root {
  --primary-color: #6366f1;
  --secondary-color: #64748b;
  --accent-color: #f59e0b;
  --success-color: #22c55e;
  --danger-color: #ef4444;
  --warning-color: #f59e0b;
  --info-color: #3b82f6;
}
```

### 2. Component Styles
```css
/* Glass Effect Components */
.glass-effect {
  background: color-mix(in srgb, var(--surface-overlay) 35%, transparent);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

/* Dark Mode Styles */
.dark {
  --background-start-rgb: 0, 0, 0;
  --background-end-rgb: 0, 0, 0;
  --foreground-rgb: 255, 255, 255;
}
```

## Theme Implementation

### 1. Global Styles
```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom theme classes */
@layer components {
  .themed-card {
    @apply bg-white dark:bg-gray-800 
           shadow-lg rounded-lg 
           transition-colors duration-200;
  }
}
```

### 2. Component-Level Theming
```typescript
// Example of themed component
const ThemedButton: React.FC<ButtonProps> = ({ children, ...props }) => {
  const { isDarkMode } = useTheme();
  
  return (
    <Button
      className={`
        ${isDarkMode ? 'p-button-dark' : 'p-button-light'}
        themed-button
      `}
      {...props}
    >
      {children}
    </Button>
  );
};
```

## Theme Configuration

### 1. TailwindCSS Configuration
```javascript
// tailwind.config.js
module.exports = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f5f7ff',
          // ... other shades
          900: '#1e2a4a',
        },
      },
      animation: {
        'gradient-x': 'gradient-x 15s ease infinite',
        'bounce-slow': 'bounce-slow 4s ease-in-out infinite',
      },
    },
  },
  plugins: [],
};
```

### 2. PrimeReact Theme Customization
```typescript
// src/app/layout.tsx
const primeReactConfig = {
  ripple: true,
  inputStyle: 'filled',
  theme: 'lara-dark-indigo',
};
```

## Component Theming Examples

### 1. DataTable
```css
.p-datatable {
  background: color-mix(in srgb, var(--surface-overlay) 30%, transparent);
  backdrop-filter: blur(12px);
}

.p-datatable .p-datatable-thead > tr > th {
  background: color-mix(in srgb, var(--surface-section) 35%, transparent);
  color: var(--text-color);
}
```

### 2. Forms
```css
.p-inputtext {
  background: color-mix(in srgb, var(--surface-overlay) 35%, transparent);
  border: 1px solid var(--surface-border);
  color: var(--text-color);
}

.p-float-label label {
  color: var(--text-color);
}
```

## Special Effects

### 1. Glass Morphism
```css
.glass-morphism {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
}
```

### 2. Animations
```css
@keyframes gradient-x {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.animate-gradient-x {
  animation: gradient-x 15s linear infinite;
  background-size: 400% 400%;
}
```

## Theme Switching

### 1. Theme Toggle Implementation
```typescript
export const ThemeProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [isDarkMode, setIsDarkMode] = useState(true);

  const toggleTheme = () => {
    setIsDarkMode(!isDarkMode);
    document.documentElement.classList.toggle('dark');
  };

  return (
    <ThemeContext.Provider value={{ isDarkMode, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

### 2. Usage in Components
```typescript
const Header: React.FC = () => {
  const { isDarkMode, toggleTheme } = useTheme();

  return (
    <Button
      icon={isDarkMode ? 'pi pi-sun' : 'pi pi-moon'}
      onClick={toggleTheme}
      className="p-button-rounded p-button-text"
    />
  );
};
```

## Easter Egg Theme

### 1. Party Mode Styles
```css
.party-mode .p-button:not(:hover) {
  animation: rainbow-bg 5s linear infinite;
}

.party-mode .p-datatable {
  animation: spin-slow 30s linear infinite;
  transform-origin: center center;
}

@keyframes rainbow-bg {
  0% { background: #ff0000; }
  17% { background: #ff8000; }
  33% { background: #ffff00; }
  50% { background: #00ff00; }
  67% { background: #0000ff; }
  83% { background: #8000ff; }
  100% { background: #ff0000; }
}
```

## Best Practices

1. **Consistency**
   - Use CSS variables for colors and values
   - Maintain consistent spacing and sizing
   - Follow component-level theming patterns

2. **Performance**
   - Use CSS transforms for animations
   - Implement proper transition classes
   - Optimize backdrop-filter usage

3. **Accessibility**
   - Maintain proper contrast ratios
   - Provide sufficient color differences
   - Support reduced motion preferences

## Customization Guide

1. **Colors**
   - Edit `tailwind.config.js` for custom colors
   - Update CSS variables in `globals.css`
   - Modify PrimeReact theme variables

2. **Components**
   - Override PrimeReact component styles
   - Add custom themed components
   - Extend existing theme classes

3. **Effects**
   - Add new animations
   - Customize transitions
   - Modify glass effects

## Related Resources
- [PrimeReact Documentation](https://primereact.org/theming/)
- [TailwindCSS Documentation](https://tailwindcss.com/docs)
- [CSS Variables Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)