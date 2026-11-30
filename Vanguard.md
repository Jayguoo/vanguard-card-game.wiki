    # Vanguard Card Game Wiki

    Welcome to the Vanguard Card Game wiki! This is your central hub for documentation.

    ## 📖 Pages

    - [Getting Started](Getting-Started)
    - Architecture
    - [Game Rules](Game-Rules)
    - Contributing

    ## Quick Links

    - [GitHub Repository](https://github.com/Jayguoo/vanguard-card-game)
    - [Issues](https://github.com/Jayguoo/vanguard-card-game/issues)
    - [Pull Requests](https://github.com/Jayguoo/vanguard-card-game/pulls)
  Then after saving that, click "New Page" and create two more:
  Page title: Getting-Started →
    # Getting Started

    ## Prerequisites

    - Node.js >= 18
    - npm

    ## Setup

    git clone https://github.com/Jayguoo/vanguard-card-game.git
    cd vanguard-card-game

    # Install and run the server
    cd server && npm install && npm run dev

    # Install and run the client (new terminal)
    cd client && npm install && npm run dev

    ## Development Workflow

    We use **Git Flow**:

    1. All development happens on `dev`
    2. Create feature branches from `dev`: `feature/my-feature`
    3. Open PRs targeting `dev`
    4. `main` is production-ready only

  Page title: Architecture →

    # Architecture

    ## Project Structure

    vanguard-card-game/
    ├── client/          # React + Vite frontend
    │   └── src/
    │       ├── components/
    │       │   ├── battle/     # Combat UI
    │       │   ├── field/      # Game field (Playmat, PlayerField, FieldCircle)
    │       │   └── pages/      # Page-level components
    │       └── hooks/          # Custom hooks (useSocket, gameActionCoordinator)
    ├── server/          # Express + Socket.IO backend
    │   ├── game/        # Game logic (GameEngine, abilities, combat)
    │   └── tests/       # Server-side tests
    ├── shared/          # Shared types and constants
    └── .github/         # CI, issue templates, Dependabot

    ## Tech Stack

    | Layer    | Technology               |
    | -------- | ------------------------ |
    | Frontend | React 18, Vite, TypeScript |
    | Backend  | Express, Socket.IO, TypeScript |
    | Realtime | WebSockets via Socket.IO |
    | Auth     | JWT + bcryptjs           |
    | Deploy   | Render                   |
    | CI       | GitHub Actions           |