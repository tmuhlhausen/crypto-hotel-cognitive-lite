# Crypto-Hotel: Neon Empire — Cognitive Lite

**Fully featured • Lightweight • Owner-only crypto mining • Zero external runtime dependencies**

A complete, browser-native implementation of the Cognitive Sovereign Edition of Crypto-Hotel.  
Single folder. Pure HTML + CSS + vanilla JS. No build step, no npm, no frameworks.

## What you get

- Cognitive nodes (rooms / corridors) with memory, coherence, and yield
- Autonomous agents that can be spawned and trained
- Full in-game $NEON economy (claim, furnish, stake, train)
- Live isometric-style canvas renderer with neon particles
- **Background owner-only crypto miner** running in a WebWorker
- LocalStorage-ready architecture (extendable)
- Mobile-friendly layout

## Owner-Only Crypto Mining

The miner is deliberately designed so that **all real cryptocurrency value flows exclusively to the game owner**.

- Players receive only the in-game token `$NEON`.
- The background worker never pays players.
- Default mode is pure local simulation (no network, zero real crypto risk).
- To enable real mining:
  1. Edit `js/config.js`
  2. Set `OWNER_WALLET` to your receiving address
  3. Optionally set `POOL_URL` and turn `SIMULATION_MODE` to `false`
  4. Redeploy

The UI panel clearly discloses that mining benefits only the owner.  
Throttle control is exposed so players (or the owner) can limit CPU impact.

**Legal / ethical note**  
Always disclose background mining. Respect device thermals and battery.  
Do not enable mining by default on first visit without explicit consent in production.

## How to run

```bash
# Any static server, or simply open index.html in a modern browser
npx serve .
# or
python -m http.server 8080
```

Then open the URL. The boot sequence loads the cognitive core, agents, and starts the owner miner.

## File map

```
crypto-hotel-cognitive-lite/
├── index.html              # Entry + UI shell
├── css/main.css            # Neon cyberpunk theme
├── js/
│   ├── config.js           # Owner wallet + all tunables (edit this)
│   ├── cognitive-core.js   # Nodes, memory, coherence
│   ├── agents.js           # Trainable autonomous agents
│   ├── economy.js          # In-game $NEON only
│   ├── owner-miner.js      # WebWorker miner → owner only
│   ├── hotel-renderer.js   # Canvas 2D neon hotel
│   └── main.js             # Wiring + game loop
├── manifest.webmanifest
└── README.md
```

## Core loop (player)

1. Claim a node (costs $NEON)
2. Place furniture → raises yield + coherence
3. Spawn / train agents → extra passive yield
4. Stake nodes for permanent multipliers
5. Watch global coherence and $NEON rise

Meanwhile the owner miner runs (or can be toggled) and only ever benefits the configured wallet.

## Extending

- Swap the canvas renderer for Three.js / WebGPU later if desired.
- Hook `Economy` and `CognitiveCore` to a real backend or wallet (Solana already present in the main Crypto-Hotel repo).
- Add more furniture, floors, or agent goals by editing the arrays in `config.js` and the respective modules.
- For real pool integration, extend the worker message handler in `owner-miner.js` to speak the pool’s stratum or HTTP protocol while keeping the wallet fixed to `CONFIG.OWNER_WALLET`.

## Relationship to full Crypto-Hotel

This is the lightweight cognitive slice.  
The main repository (`tmuhlhausen/Crypto-Hotel`) already contains a production-grade backend, Solana settlement, rich furniture system, and multiplayer sockets.  
Use this Lite version for rapid prototyping, demos, offline play, or as the client-side cognitive layer that can later talk to the full backend.

---

Built as a self-contained, revenue-aware, owner-monetized cognitive hotel that stays under a few dozen kilobytes of JS and runs anywhere a modern browser exists.
