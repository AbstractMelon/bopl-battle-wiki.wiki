# Packet Information
Details about different packet types and their purposes.

## Packet Sizes and Functions

### 105 - Game Start Packet
- **Purpose**: Initiates the game.
- **Sender**: Host
- **Functions**:
  - Starts the game and decides the next level.
  - Syncs all teams, abilities, and colors (resulting in a larger packet size).

### 1 - Game Lobby Packet Handler
- **Purpose**: Manages game lobby actions.
- **Sender**: Various Clients
- **Functions**:
  - Requests the host client to start the game.
  - Handles "ready up" rejections.
  - Manages undoing a "ready up".
  - Allows lobby owner to revert to ability select.
  - Handles player suggestions to revert to ability select.

### 3 - Lobby Data Sync Packet
- **Purpose**: Synchronizes lobby data.
- **Sender**: Various Clients
- **Data Synced**:
  - Player color
  - Player team
  - Player ready status

### 4 - Player Ready Packet
- **Purpose**: Manages player readiness.
- **Sender**: Various Clients
- **Functions**:
  - Indicates when a player is ready.
  - Syncs player's abilities with other players.
  - Note: Players can change abilities mid-game.

### 15 - Comprehensive Sync Packet
- **Purpose**: Ensures comprehensive synchronization.
- **Sender**: Host
- **Functions**:
  - Ensures unique player colors.
  - Syncs all options in the ability select.

### 2 - Lobby Initialization Packet
- **Purpose**: Initializes the lobby.
- **Sender**: Host
- **Structure**:
  - First byte: Number of abilities.
  - Second byte: Buffer to distinguish it from the first packet size.

### 6 - Acknowledgment Packet (ACK)
- **Purpose**: Acknowledges packets or pings.
- **Sender**: Various Clients
- **Functions**:
  - Sent every frame to clients.
  - Either pings (packet size 5) or acknowledges a ping (packet size 6).

## Data Table

| Packet Size | Purpose                     | Sender         | Functions/Details                                      |
|-------------|-----------------------------|----------------|-------------------------------------------------------|
| 105         | Game Start Packet           | Host           | Initiates game, syncs teams, abilities, and colors.    |
| 1           | Game Lobby Packet Handler   | Various Clients| Manages game lobby actions.                           |
| 3           | Lobby Data Sync Packet      | Various Clients| Syncs player color, team, and readiness status.        |
| 4           | Player Ready Packet         | Various Clients| Indicates player readiness and syncs abilities.        |
| 15          | Comprehensive Sync Packet   | Host           | Ensures unique player colors, syncs all ability options.|
| 2           | Lobby Initialization Packet | Host           | Initializes lobby with number of abilities.            |
| 6           | Acknowledgment Packet (ACK) | Various Clients| Acknowledges packets or pings.                         |
