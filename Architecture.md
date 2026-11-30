# Architecture

## Project Structure

```
vanguard-card-game/
├── client/          # React + Vite frontend
│   └── src/
│       ├── components/
│       │   ├── battle/     # Combat UI (ActionPanel, etc.)
│       │   ├── field/      # Game field (Playmat, PlayerField, FieldCircle)
│       │   └── pages/      # Page-level components (VanguardGame)
│       └── hooks/          # Custom hooks (useSocket, gameActionCoordinator)
├── server/          # Express + Socket.IO backend
│   ├── game/        # Game logic (GameEngine, abilities, combat)
│   └── tests/       # Server-side tests
├── shared/          # Shared types and constants
└── .github/         # CI, issue templates, Dependabot
```

## Tech Stack

| Layer    | Technology               |
| -------- | ------------------------ |
| Frontend | React 18, Vite, TypeScript |
| Backend  | Express, Socket.IO, TypeScript |
| Realtime | WebSockets via Socket.IO |
| Auth     | JWT + bcryptjs           |
| Build    | TypeScript compiler      |
| CI       | GitHub Actions           |
| Deploy   | Render                   |

## Data Flow

```
Client (React) <--Socket.IO--> Server (Express)
                                   └── GameEngine
                                       ├── abilities.ts
                                       └── combat.ts
```

The `GameEngine` manages all game state server-side. Clients send actions via socket events, the engine processes them and broadcasts the updated state back to all connected players.
