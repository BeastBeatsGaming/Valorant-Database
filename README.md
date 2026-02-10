# Valorant Database

A modern, interactive database application showcasing all of Valorant's in-game content including agents, weapons, buddies, bundles, maps, player cards, and game modes. Built with Next.js, React, and TypeScript with a sleek, dark-mode-first UI.

## ✨ Features

- 🎮 **Comprehensive Database** - Browse agents, weapons, buddies, bundles, maps, player cards, and game modes
- 🌙 **Dark/Light Mode** - Toggle between themes for comfortable viewing
- 📱 **Responsive Design** - Optimized for desktop and mobile devices
- ⚡ **Fast Performance** - Built with Next.js 15 and Turbopack for lightning-fast load times
- 🎨 **Beautiful UI** - Custom-designed components with smooth animations
- ♿ **Accessible** - Built with accessibility in mind using Radix UI
- 🔄 **Real-time Data** - Axios integration for API calls

## 🛠️ Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) with React 19
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **UI Components**: [Radix UI](https://www.radix-ui.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **HTTP Client**: [Axios](https://axios-http.com/)
- **Theme Management**: [next-themes](https://github.com/pacocoursey/next-themes)

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ or higher
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "Valorant Database"
   ```

2. **Install dependencies**
   ```bash
   cd react-app
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📦 Available Scripts

In the `react-app` directory, you can run:

- **`npm run dev`** - Start development server with Turbopack (faster builds)
- **`npm run build`** - Create an optimized production build
- **`npm start`** - Run the production server
- **`npm run lint`** - Run ESLint to check code quality
- **`npm run deploy`** - Deploy to GitHub Pages

## 📁 Project Structure

```
react-app/
├── app/                          # Next.js app directory
│   ├── page.tsx                 # Homepage
│   ├── layout.tsx               # Root layout
│   ├── globals.css              # Global styles
│   └── dashboard/               # Dashboard section
│       ├── layout.tsx
│       ├── page.tsx
│       ├── agents/              # Valorant agents
│       ├── buddies/             # Character buddies
│       ├── bundles/             # Item bundles
│       ├── gamemodes/           # Game modes
│       ├── maps/                # Valorant maps
│       ├── player-cards/        # Player cards
│       └── weapons/             # Weapons arsenal
├── components/                   # React components
│   ├── *-card.tsx              # Card components for different content
│   ├── app-sidebar.tsx          # Sidebar navigation
│   ├── nav-*.tsx                # Navigation components
│   └── ui/                      # Reusable UI primitives
│       ├── card.tsx
│       ├── button.tsx
│       ├── sidebar.tsx
│       ├── mode-toggle.tsx
│       ├── theme-provider.tsx
│       └── ...
├── hooks/                        # Custom React hooks
│   ├── use-mobile.ts            # Mobile detection
│   └── use-outside-click.ts     # Click outside handler
├── lib/                          # Utility functions
│   └── utils.ts
├── services/                     # API services
├── public/                       # Static assets
└── package.json                  # Project dependencies
```

## 🎯 Pages Overview

- **Home** (`/`) - Landing page
- **Dashboard** (`/dashboard`) - Main content hub
  - **Agents** (`/dashboard/agents`) - Browse all Valorant agents
  - **Weapons** (`/dashboard/weapons`) - Weapon arsenal
  - **Maps** (`/dashboard/maps`) - Available maps
  - **Buddies** (`/dashboard/buddies`) - Character buddies
  - **Bundles** (`/dashboard/bundles`) - Item bundles
  - **Game Modes** (`/dashboard/gamemodes`) - Game mode information
  - **Player Cards** (`/dashboard/player-cards`) - Profile cards

## 🎨 Design System

The project includes a comprehensive UI component library built on Radix UI primitives for consistency and accessibility:
- Alert dialogs, avatars, buttons, cards, dropdowns, inputs, tooltips, and more
- Theme provider with dark/light mode support
- Custom typography and animation utilities
- Responsive sidebar navigation

## 📝 Configuration Files

- **`tsconfig.json`** - TypeScript configuration
- **`next.config.ts`** - Next.js configuration
- **`tailwind.config.ts`** - Tailwind CSS configuration
- **`eslint.config.mjs`** - ESLint rules
- **`postcss.config.mjs`** - PostCSS configuration

## 🌐 Deployment

The project is configured for GitHub Pages deployment:

```bash
npm run deploy
```

Update the `homepage` field in `package.json` with your repository URL.

## 📚 Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Radix UI Components](https://www.radix-ui.com/docs/primitives/overview/introduction)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## 📄 License

This project is open source and available under the MIT License.

---

**Happy coding! 🎮**
