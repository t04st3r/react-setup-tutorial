# React Setup Tutorial

A step-by-step guide to creating a React application with Vite, TypeScript, and SCSS support.

## Prerequisites

This project requires:
- Node.js v22.20.0
- npm 11.6.2

### Installing Node.js and npm with nvm

1. Check if nvm is already installed:
   ```bash
   nvm -v
   ```
   If you see a version number, nvm is already installed. Skip to step 4.

2. Install nvm (Node Version Manager):
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
   ```

3. Close and reopen your terminal, or run:
   ```bash
   source ~/.bashrc  # or ~/.zshrc if using zsh
   ```

4. Verify nvm installation:
   ```bash
   nvm -v
   ```
   You should see the nvm version number (e.g., 0.39.0).

5. Install Node.js v22.20.0:
   ```bash
   nvm install 22.20.0
   ```

6. Use the installed version:
   ```bash
   nvm use 22.20.0
   ```

7. Verify the installation:
   ```bash
   node --version  # Should output v22.20.0
   npm --version   # Should output 11.6.2
   ```

## Setup Instructions

### Step 1: Create a new Vite project with React and TypeScript

```bash
npm create vite@latest my-react-app -- --template react-ts
cd my-react-app
```

### Step 2: Install dependencies

```bash
npm install
```

### Step 3: Upgrade to React 19.2

```bash
npm install react@19.2 react-dom@19.2
npm install -D @types/react@19.2 @types/react-dom@19.2
```

### Step 4: Install SCSS support

```bash
npm install -D sass
```

### Step 5: Project Structure

The project will have the following structure:
```
my-react-app/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── HelloWorld.tsx
│   │   └── HelloWorld.scss
│   ├── App.tsx
│   ├── App.scss
│   ├── main.tsx
│   └── vite-env.d.ts
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

### Step 6: Create a Hello World Component

Create `src/components/HelloWorld.tsx`:
```tsx
import './HelloWorld.scss';

function HelloWorld() {
  return (
    <div className="hello-world">
      <h1>Hello, world!</h1>
    </div>
  );
}

export default HelloWorld;
```

Create `src/components/HelloWorld.scss`:
```scss
.hello-world {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

  h1 {
    color: white;
    font-size: 3rem;
    font-weight: bold;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
  }
}
```

### Step 7: Update App.tsx

Replace the content of `src/App.tsx`:
```tsx
import HelloWorld from './components/HelloWorld';

function App() {
  return <HelloWorld />;
}

export default App;
```

### Step 8: Clean up default styles (optional)

Update `src/index.css` to remove default margins:
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

## Available Scripts

### Development Server

Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production

Build the app for production:
```bash
npm run build
```

This command will:
- Compile TypeScript to JavaScript
- Compile SCSS to CSS
- Minify all assets (JS, CSS, images)
- Optimize for production
- Output everything to the `dist/` folder

### Preview Production Build

Preview the production build locally:
```bash
npm run preview
```

## What's Included

- **Vite**: Fast build tool and development server with Hot Module Replacement (HMR)
- **React 19.2**: Latest version of React with improved performance and new features
- **TypeScript**: Type-safe JavaScript with full IDE support
- **SCSS**: Powerful CSS preprocessor with variables, nesting, and mixins
- **Production Build**: Optimized, minified bundle with code splitting

## Build Output

After running `npm run build`, you'll find:
- `dist/index.html` - Minified HTML entry point
- `dist/assets/` - All compiled, minified JavaScript and CSS files with content hashes

## Browser Support

The default configuration supports:
- Chrome, Edge, Safari, Firefox (latest versions)
- For custom browser targets, modify `vite.config.ts`

## Next Steps

- Add routing with React Router
- Add state management (Redux, Zustand, etc.)
- Add testing (Vitest, React Testing Library)
- Add linting (ESLint) and formatting (Prettier)
- Configure CI/CD pipeline

## License

MIT
