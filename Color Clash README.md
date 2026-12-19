# Color Clash

A fast, two-player tapping game for a single phone. Two players share one screen, each taps their own colour as fast as they can, and the boundary between the colours moves. First to fill the whole screen wins.

No signup. No backend. No internet needed after the first load.

## The Concept

The screen is split into two coloured zones, one per player. Both start at 50%. Every tap pushes the boundary into the opponent’s zone. Tap faster than your opponent and your colour takes over.

It is a pure speed duel: easy to learn in five seconds, hard to put down.

## How to Play

1. Open the game and enter both player names. Defaults are Player 1 and Player 2.
2. Tap **Change Color** next to a name to pick that player’s colour.
3. Tap **Start Game**. A 3, 2, 1 countdown plays, then GO.
4. Player 1 taps the top half, Player 2 taps the bottom half. Both can tap at the same time.
5. Each tap moves the boundary toward the opponent.
6. The first player to reach 100% of the screen wins.
7. The winner screen shows the winner’s name and both tap counts. Choose **Play Again** or **Change Names**.

## Game Rules

- Both players play at the same time, using two fingers on the same screen.
- Each player can only affect their own zone.
- The whole coloured zone is the tap target. There are no separate buttons.
- Each tap moves the boundary by 2%. A player needs 25 net taps to win from the 50% start.
- Territory always stays between 0% and 100% and always adds up to 100%.
- Taps are ignored during the countdown and after the match ends.
- Each finished match records exactly one win, even if several taps land at the same moment.

## Features

### Gameplay

- Full-screen, distraction-free play area.
- Live tap count and territory percentage for each player.
- Smooth boundary movement and a small pulse on every tap.
- Multi-touch support through Pointer Events, so it works with touch and mouse.
- Page scrolling, zooming, text selection and context menus are blocked during play.
- Short vibration on a win, on devices that support it.

### Player Setup

- Custom names, up to 16 characters.
- Last-used names are remembered.
- Names must be different, so wins are tracked separately.

### Custom Colours

- A palette of 12 colours: Green, Red, Blue, Orange, Purple, Pink, Teal, Amber, Lime, Indigo, Brown and Slate.
- Players cannot pick the same colour.
- Selected colours are remembered.
- The title “Color Clash” takes Player 1’s colour for “Color” and Player 2’s colour for “Clash”.
- Text on each zone switches between white and dark automatically so it stays readable on any colour.

### Win History

- A leaderboard ranked by total wins, highest first.
- Players with equal wins share the same rank.
- Records are matched by name, ignoring upper and lower case, so the same name always adds to the same record.
- Changing a name never deletes older records.
- **Clear History** asks for confirmation before deleting everything.

### Design

- Mobile-first layout that uses the full viewport, with safe-area support for notched phones.
- Light and Dark mode, following the device setting automatically.
- Compact homepage with Help and Privacy modals in the footer.

## What It Does Not Have

- No accounts, login or signup.
- No server, database or external API.
- No online multiplayer. Both players use the same device.
- No ads, analytics or tracking.
- No sound effects.
- No AI or single-player mode.

## Data and Privacy

Everything is stored in your browser’s LocalStorage on your own device:

- Player names.
- Chosen colours.
- Win records.

Nothing is sent anywhere. Clearing history in the app, or clearing your browser data, removes the records. If LocalStorage is unavailable, the game still works for the current session but records will not survive a refresh.

## Tech

- A single HTML file with plain HTML, CSS and JavaScript.
- No frameworks, no dependencies, no build step.
- Can be hosted on any static host, or simply opened in a browser.

## Configuration

Game speed is controlled by one constant, `STEP`, in the script. It is the percentage of territory moved per tap, set to 2 by default. Raise it for a faster game, lower it for a longer one.

## Project Structure

All the code lives in `color-clash.html`, organised into clear sections: storage, views, game logic, setup, colours and info modals.

## Version History

- **v1.0**: Core two-player game, names, win history, LocalStorage.
- **v1.1**: Custom colours, dynamic title, Help and Privacy modals, Light and Dark mode.
- **v1.2**: Compact homepage with a Change Color modal and a slimmer info line.
