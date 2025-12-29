# ArcadeVerse - Premium Gaming Site

## Setup Instructions
**Note:** It appears that `node` and `npm` are not currently installed or available in your terminal path. You will need to install Node.js to run this application.

1. **Install Node.js**: Download and install from [nodejs.org](https://nodejs.org/).
2. **Install Dependencies**:
   ```bash
   npm install
   ```
3. **Setup Convex Service**:
   ```bash
   npx convex dev
   ```
   Follow the prompts to log in and create a new project.
4. **Run the Application**:
   ```bash
   npm run dev
   ```

## Project Structure
- `src/games/TapTheColor.jsx`: The implementation of the Tap The Color game (Recreated as a React Component).
- `src/App.jsx`: Main application layout and routing.
- `convex/`: Backend logic and database schema.

## Features
- **Convex Integration**: Database schema (`convex/schema.ts`) and API functions (`convex/games.ts`) are ready.
- **Responsive Design**: Glassmorphism UI with premium dark theme.
- **Routing**: Setup with `react-router-dom`.
