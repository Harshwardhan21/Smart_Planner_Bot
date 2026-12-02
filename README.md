# Smart Planner Bot (Smart Travel Planner)

A Java-based Telegram bot for planning inter-city road travel across 30 major Indian cities. It calculates shortest routes using Dijkstra's algorithm, estimates fuel costs, and supports live in-memory traffic alerts and route-specific fuel price adjustments.

## Features

- **Interactive Telegram Menu (`/start`)** with step-by-step prompts (`a`/`b`/`c`/`d`)
- **Shortest Route Calculation (`a`)**: Finds the shortest path between supported cities using Dijkstra's algorithm, displaying the route, total distance (km), estimated fuel cost (₹), and active traffic alerts.
- **Traffic Alerts (`b`)**: Add custom traffic alert messages to any direct route segment so future route queries display them.
- **Fuel Cost Adjustments (`c`)**: Adjust fuel prices (e.g., `+5.0` or `-2.5` ₹) on specific route segments.
- **Preloaded City Graph**: Includes 30 Indian cities (Mumbai, Delhi, Bangalore, Hyderabad, Chennai, Kolkata, Pune, Jaipur, and more) with bidirectional route distances and per-city fuel prices.

## Tech Stack

- **Language:** Java 23
- **Build Tool:** Apache Maven
- **Libraries (from `pom.xml`):**
  - `com.github.pengrad:java-telegram-bot-api` (`6.9.0`) — Telegram Bot API client
  - `com.fasterxml.jackson.core:jackson-databind` (`2.15.0`) — JSON handling

## Prerequisites

- **JDK 23** (configured in `pom.xml`)
- **Apache Maven 3.x**
- A Telegram bot token created via [@BotFather](https://t.me/BotFather)

## Environment Variables

The bot reads its Telegram token from the environment at startup (no secrets are stored in source code):

| Variable | Required | Description |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | Yes | Telegram Bot API token from `@BotFather` |

See [.env.example](.env.example) for a template.

## Setup & Run

1. **Set the environment variable:**

   **PowerShell (Windows):**
   ```powershell
   $env:TELEGRAM_BOT_TOKEN="your_telegram_bot_token_here"
   ```

   **Bash (macOS / Linux):**
   ```bash
   export TELEGRAM_BOT_TOKEN="your_telegram_bot_token_here"
   ```

2. **Build the project:**
   ```bash
   mvn clean install
   ```

3. **Run the bot:**
   ```bash
   mvn exec:java -Dexec.mainClass="Main"
   ```
   Alternatively, run `Main.java` directly from your IDE (e.g., IntelliJ IDEA) with `TELEGRAM_BOT_TOKEN` configured in the run configuration's environment variables.

4. **Use the bot on Telegram:**
   Open your bot chat in Telegram and send `/start`.
