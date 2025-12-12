# 2D Car Drift Game

An interactive 2D car drift game built with **Next.js** and **React**. Experience realistic car physics, multiple vehicle options, voice controls, and smooth mobile-responsive gameplay.

## Features

- 🚗 **Multiple Car Options** - Select from various vehicles with different specs and handling characteristics
- 🎮 **Dual Control Methods** - Keyboard controls and mobile touch buttons for responsive gameplay
- 🎤 **Voice Controls** - Control your car using voice commands (experimental feature)
- 📱 **Mobile Responsive** - Optimized for desktop and mobile devices with touch-friendly UI
- 🎨 **Modern UI** - Built with Tailwind CSS and Material-UI for a polished interface
- ⚙️ **Realistic Physics** - Car physics simulation including drift mechanics
- 🎯 **Settings Control** - Customize game settings and audio preferences

## Tech Stack

- **Framework**: Next.js 10.0.3
- **UI Library**: React 17.0.1
- **Styling**: Tailwind CSS, SCSS, Material-UI
- **State Management**: React Context API
- **Voice Control**: Built-in audio/speech API integration
- **Build Tools**: PostCSS, Autoprefixer

## Project Structure

```
.
├── components/          # React components (Canvas, Car, Controls, etc.)
├── context/             # React Context for state management
├── hooks/               # Custom React hooks
├── libs/                # Utility libraries and helpers
├── pages/               # Next.js pages
├── public/              # Static assets and images
├── assets/              # Stylesheets and additional images
├── data/                # Game data and configuration
├── config.js            # Application configuration
└── package.json         # Project dependencies
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/2d-car-game.git
   cd 2d-car-game
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to play the game.

### Production Build

```bash
npm run build
npm start
```

## Controls

### Keyboard

- **Arrow Keys** - Move the car (up/down/left/right)
- **Space** - Brake/Stop

### Mobile

- **Touch Buttons** - On-screen control buttons for mobile gameplay
- **Voice** - Use the mic button for voice-based controls

## Car Selection

Select different cars with varying specs:

- Speed
- Acceleration
- Handling
- Drift capability

Check the CarSelector component to view available vehicles and their specifications.

## Configuration

Key configuration files:

- `config.js` - Main application settings
- `tailwind.config.js` - Tailwind CSS customization
- `next.config.js` - Next.js build configuration
- `jsconfig.json` - JavaScript/TypeScript configuration

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run linter (if configured)

## Browser Support

- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see LICENSE file for details

## About

For more information, visit the [About](http://localhost:3000/about) page in the game.

## Future Enhancements

- [ ] Multiplayer gameplay
- [ ] Leaderboard system
- [ ] More vehicle options
- [ ] Advanced physics simulation
- [ ] Sound effects and music
- [ ] Obstacle courses
- [ ] Performance metrics

---

**Enjoy the game and happy drifting! 🏁**
