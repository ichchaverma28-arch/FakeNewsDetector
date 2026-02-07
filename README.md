# React

A modern React-based project utilizing the latest frontend technologies and tools for building responsive web applications.

## 🚀 Features

- **React 18** - React version with improved rendering and concurrent features
- **Vite** - Lightning-fast build tool and development server
- **Redux Toolkit** - State management with simplified Redux setup
- **TailwindCSS** - Utility-first CSS framework with extensive customization
- **React Router v6** - Declarative routing for React applications
- **Data Visualization** - Integrated D3.js and Recharts for powerful data visualization
- **Form Management** - React Hook Form for efficient form handling
- **Animation** - Framer Motion for smooth UI animations
- **Testing** - Jest and React Testing Library setup

## 📋 Prerequisites

- Node.js (v14.x or higher)
- npm or yarn

## 🛠️ Installation

1. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```
   
2. Start the development server:
   ```bash
   npm start
   # or
   yarn start
   ```

## 📁 Project Structure

```
react_app/
├── public/             # Static assets
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/          # Page components
│   ├── styles/         # Global styles and Tailwind configuration
│   ├── App.jsx         # Main application component
│   ├── Routes.jsx      # Application routes
│   └── index.jsx       # Application entry point
├── .env                # Environment variables
├── index.html          # HTML template
├── package.json        # Project dependencies and scripts
├── tailwind.config.js  # Tailwind CSS configuration
└── vite.config.js      # Vite configuration
```

## 🧩 Adding Routes

To add new routes to the application, update the `Routes.jsx` file:

```jsx
import { useRoutes } from "react-router-dom";
import HomePage from "pages/HomePage";
import AboutPage from "pages/AboutPage";

const ProjectRoutes = () => {
  let element = useRoutes([
    { path: "/", element: <HomePage /> },
    { path: "/about", element: <AboutPage /> },
    // Add more routes as needed
  ]);

  return element;
};
```

## 🎨 Styling

This project uses Tailwind CSS for styling. The configuration includes:

- Forms plugin for form styling
- Typography plugin for text styling
- Aspect ratio plugin for responsive elements
- Container queries for component-specific responsive design
- Fluid typography for responsive text
- Animation utilities

## 📱 Responsive Design

The app is built with responsive design using Tailwind CSS breakpoints.


## 📦 Deployment

Build the application for production:

```bash
npm run build
```

---

## 🌐 Deploy as a Web App

The app is a single-page application (SPA). Deploy it for free using one of these options.

### Option 1: Vercel (recommended)

1. Go to **[vercel.com](https://vercel.com)** and sign in with GitHub.
2. Click **Add New** → **Project**.
3. Import **[github.com/ichchaverma12/FakeNewsDetector](https://github.com/ichchaverma12/FakeNewsDetector)**.
4. Leave **Build Command** as `npm run build` and **Output Directory** as `dist`.
5. Click **Deploy**. Your app will be live at `https://your-project.vercel.app`.

Every push to `main` will auto-deploy.

### Option 2: Netlify

1. Go to **[netlify.com](https://netlify.com)** and sign in with GitHub.
2. Click **Add new site** → **Import an existing project** → **GitHub**.
3. Choose the **ichchaverma12/FakeNewsDetector** repo.
4. Build command: `npm run build`  
   Publish directory: `dist`
5. Click **Deploy site**. Your app will be at `https://your-site-name.netlify.app`.

The repo includes `netlify.toml` and `public/_redirects` so routes like `/article-analysis` and `/dashboard` work correctly.

### Option 3: Build and upload manually

```bash
npm run build
```

Then upload the contents of the `dist` folder to any static host (e.g. **GitHub Pages**, **Cloudflare Pages**, or any web server). Ensure the server is configured to serve `index.html` for all paths (SPA fallback).

---

## 📤 Pushing to GitHub

### 1. Install Git (if needed)

- Download: [https://git-scm.com/download/win](https://git-scm.com/download/win)
- Run the installer and restart your terminal when done.

### 2. Repository

This project is hosted at: **[github.com/ichchaverma12/FakeNewsDetector](https://github.com/ichchaverma12/FakeNewsDetector)**

### 3. Push your code to GitHub

Open a terminal in your project folder (`C:\FakeNewsDetecter`) and run:

```bash
git init
git add .
git commit -m "Initial commit: Fake News Detector app"
git branch -M main
git remote add origin https://github.com/ichchaverma12/FakeNewsDetector.git
git push -u origin main
```

If the repo already has commits (e.g. an initial README), use:

```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### 4. SSH (optional)

```bash
git remote add origin git@github.com:ichchaverma12/FakeNewsDetector.git
git push -u origin main
```

### 5. Optional: GitHub CLI

If you use [GitHub CLI](https://cli.github.com/), you can create the repo and push in one go:

```bash
git init
git add .
git commit -m "Initial commit: Fake News Detector app"
git remote add origin https://github.com/ichchaverma12/FakeNewsDetector.git
git push -u origin main
```


