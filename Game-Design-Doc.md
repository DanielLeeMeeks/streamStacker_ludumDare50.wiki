# Stream Stacker
Stream Stacker is a co op game player in Twitch IRC chat.  Player/viewer control block that drop onto a tower (like Tetris) and try to balance them to build the tallest tower.

## Key Features
Twitch chat integration.

## Platform
Stream Stacker will run on Windows and Mac.  Stream Stacker should be lightweight enough that it can run while a streaming program, like OBS, is also running and streaming and should be able to be left running for hours at a time without any interaction from the host computer.

## Game Mechanics

### Core Game Play

1. Player types a command to join the game in chat.
2. At the start of a round players are randomly ordered to take turns.
3. The game cycles between each player giving them a random block to drop.
4. The player uses twitch commands to move the block before it drops.
5. If a player causes the tower to fall over (or more then X amount of block fall off) the round ends.

### Player Controls
* **!join** Join the next round.
* **!leave** Leave the game mid round.
* **!up [spaces]** Move the block up.
* **!down [spaces]** Move the block down.
* **!left [spaces]** Move the block left.
* **!right [spaces]** Move the block right.
* **!rotate [times]** Rotate the block.

### Admin Controls
* **!start** Start a round early.
* **!end** End a round early.
* **!mode [modeName]** Change game mode.

## Interface
![](https://raw.githubusercontent.com/DanielLeeMeeks/streamStacker_ludumDare50/2b4ff91aab265935dcacd8afb5a7153443bccef9/_raw/Mock%20ups/UI.png)

## Art/Graphics

### 3D Models
Blocks needed
![](https://raw.githubusercontent.com/DanielLeeMeeks/streamStacker_ludumDare50/2b4ff91aab265935dcacd8afb5a7153443bccef9/_raw/Mock%20ups/Blocks.png)

## Code/Script Breakdown

### Game Manager

### TwitchIRC
This script reads and Twitch messages and send them to the chat decoder. It also posts chats to Twitch.

### Chat Decoder
This script decodes chat messages and triggers the correct functions.

### Player
* int id
* string displayName
* string platform="twitch"
* int score=0

### Block

### Player/Block Controls