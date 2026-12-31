# Cardigarch

A realtime multiplayer card game for two to four players. I designed it, built it and run it. More than 3,500 matches have been played.

**[Play it in your browser](https://cardigarch.com)** (free, no sign-up)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/board-dark.png">
  <img src="./assets/board-light.png" alt="A four-player Cardigarch table: each player's property sets, the deck, and your hand of cards">
</picture>

<sub>The game board, shown with sample players.</sub>

The source is private because the game is live. This page explains how it works. One piece of it is open source: [resilient-socket](https://github.com/Aditya130805/resilient-socket), the client code that keeps connections alive.

## How it fits together

```mermaid
flowchart LR
  Browser["Browser<br/>Next.js, React"]
  Server["Game server<br/>Django, Channels"]
  Redis[("Redis<br/>game snapshots")]
  Postgres[("PostgreSQL<br/>accounts, results")]
  Browser <-->|"WebSocket: moves and state"| Server
  Browser -->|"HTTPS: accounts, stats"| Server
  Server --> Redis
  Server --> Postgres
```

The server holds the real game and checks every move. The browser only shows what the server sends it.

## Three problems worth explaining

### 1. Players lose their connection mid-game

Phones lock, trains enter tunnels, and people refresh. A dropped player has 120 seconds to come back before the game ends.

My first version replayed missed events to whoever returned. That kept breaking, because every prompt (pay rent, block a steal, discard) needed its own replay logic. I deleted all of it. The server now sends the full current state, and the screen is built from that alone. Reconnecting works the same way as loading the page.

### 2. The server restarts while people are playing

Live games sit in the server's memory, so a deploy would have ended all of them. The server now saves a snapshot to Redis after each move, and the first player to reconnect brings the game back.

Two details mattered:

- **Order.** Two saves on separate connections can land in the wrong order, leaving an old snapshot on top. Each game's saves now go through a lock, one at a time.
- **Countdowns.** If a player was already disconnected when the server restarted, nothing was left to end their 120 seconds, and the game hung. The countdown is now saved too, and resumes with the time that was left.

### 3. Bots that play well enough to be fun

All three difficulty levels share one function that scores a position. They differ only in how far ahead they look:

| Level | How it picks a move |
|---|---|
| Easy | Any legal move, at random |
| Medium | The best single move |
| Hard | Plans ahead with a beam search over its turn |

Tuning that one function improves Medium and Hard together.

## Tests

2,835 automated tests passed in the latest runs (1,966 on the server, 869 in the browser code, December 2026). They run on GitHub Actions when the code changes.

## The main trade-off

All live games run in a single server process. That keeps the rules simple and fast, and it is enough for today's traffic. It also means I can't add a second server without first deciding which one owns each game. That is what I would build next if the game outgrew one machine.

## Built with

Python, Django, Channels, PostgreSQL, Redis, TypeScript, JavaScript, React and Next.js. Hosted on Railway and Vercel.

Made by [Aditya Agarwal](https://github.com/Aditya130805).
