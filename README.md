# Distributed-Puzzle-Game
Good choice—that idea is genuinely interesting and doable as a solid C++ + networking project if you scope it properly. Let’s turn Distributed Puzzle Game into something you can actually build step by step.

🎯 1. Finalize Your Game Concept (Keep It Focused)
🔹 Core Idea (refined)

A multiplayer puzzle where:

Each player sees different information
Players must communicate to solve it
No one can solve it alone
🔹 Simple Example (MVP)

3 players:

Player A: sees symbols (🔺 ⬛ ⭕)
Player B: sees rules (“triangle = 3”, “circle = 1”)
Player C: sees target (“sum = 7”)

They must communicate → input correct combination → door opens

👉 Start simple. Don’t try complex puzzles first.

🧱 2. System Architecture (Very Important)
🔹 Use Client–Server Model
Server (C++):
Controls puzzle logic
Assigns roles
Validates answers
Clients (UE5 or custom C++ UI):
Display partial info
Send player inputs
🔹 Flow:
Player connects → Server assigns role → 
Server sends partial data → 
Players communicate → 
Send answer → Server checks → Result
🛠️ 3. Tech Stack (Recommended)
Option A (Best for you since you use UE5):
Unreal Engine 5 (C++)
Built-in multiplayer system (Replication)
Option B (Pure C++ - harder but impressive):
Rendering: SFML / SDL
Networking: Boost.Asio or ENet

👉 I strongly recommend UE5 + C++ for faster development + visuals.

🧩 4. Game Design Structure
🔹 Roles System
enum class PlayerRole {
    SYMBOL_VIEWER,
    RULE_VIEWER,
    GOAL_VIEWER
};
🔹 Puzzle Data Structure
struct PuzzleData {
    std::vector<std::string> symbols;
    std::map<std::string, int> rules;
    int targetValue;
};
🔹 Player State
struct PlayerState {
    int playerId;
    PlayerRole role;
};
🌐 5. Networking Logic (Core Part)
🔹 Server Responsibilities
Assign roles randomly
Send filtered data to each client
Receive answers
Validate solution
🔹 Example Logic (Pseudo-code)
void AssignRoles(std::vector<Player>& players) {
    players[0].role = SYMBOL_VIEWER;
    players[1].role = RULE_VIEWER;
    players[2].role = GOAL_VIEWER;
}
🔹 Sending Partial Data
if(player.role == SYMBOL_VIEWER)
    Send(symbols);

if(player.role == RULE_VIEWER)
    Send(rules);

if(player.role == GOAL_VIEWER)
    Send(target);
🎮 6. UE5 Implementation Guide
Step 1: Create Multiplayer Project
Enable Online Subsystem
Use Listen Server first (simpler)
Step 2: Create Classes
GameMode → controls puzzle logic (server only)
PlayerController → handles input
PlayerState → stores role
GameState → shared info
Step 3: Assign Roles (Server Side)
void AMyGameMode::AssignRoles() {
    for (auto Player : Players) {
        // Assign different roles
    }
}
Step 4: Replicate Data (IMPORTANT)

Use UE5 replication:

UPROPERTY(Replicated)
PlayerRole Role;
Step 5: Show UI Based on Role
if(Role == SYMBOL_VIEWER)
    ShowSymbolsUI();
💬 7. Communication System

You have 3 options:

Easy:
Use voice chat (built-in or Discord)
Medium:
In-game text chat
Advanced:
Restricted communication (only certain words allowed 👀)
🧪 8. Puzzle Validation
Example:
bool CheckSolution(std::vector<std::string> input) {
    int sum = 0;
    for(auto s : input)
        sum += rules[s];

    return sum == targetValue;
}
🎨 9. Make It Feel Like a Game

Add:

Timer ⏱️
Sound effects 🔊
Visual feedback (door opens, light turns green)
Multiple rounds
🚀 10. Expand Later (Don’t Do Initially)

After MVP works:

More players (4–6 roles)
Random puzzle generator
Difficulty scaling
Matchmaking system
⚠️ Common Mistakes (Avoid These)

❌ Sending all data to all players
❌ Putting logic on client (easy to cheat)
❌ Making puzzle too complex at start
❌ Ignoring latency issues

🧠 Pro Tip (Important for Projects)

Explain this in your viva/interview:

“This game uses asymmetric information distribution and server-authoritative validation, making it
