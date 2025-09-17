# 2048 Game (HTML, CSS, JavaScript)

A simple implementation of the classic 2048 puzzle game, built using vanilla JavaScript, HTML, and CSS. The game is played on a 4×4 grid where players combine tiles with the same number to reach the 2048 tile.

# Features
- Classic 2048 mechanics (merge tiles by sliding).
- Keyboard controls (Arrow keys).
- Dynamic tile colors based on values.
- Score tracking.
- Restart button to reset the game.
- Responsive design with smooth animations.

# Controls
- Arrow Keys:
  - Left → Slide tiles left
  - Right → Slide tiles right
  - Up → Slide tiles up
  - Down → Slide tiles down

## How to Run
1. Download or clone this repository.
2. Open the `index.html` file in any modern web browser.
3. Start playing with your arrow keys!

# Project Structure
index.html   # Main HTML file (contains CSS + JS inside)
README.md    # Project documentation

# How the Game Works
1. The game starts with two tiles (2 or 4).
2. Use arrow keys to slide tiles:
   - Tiles move as far as possible in the chosen direction.
   - If two tiles of the same number collide, they merge into one.
3. After each move, a new tile (2 or 4) spawns in an empty cell.
4. The game ends when there are no moves left (no empty cells and no adjacent equal tiles).

# Goal
- Combine numbers until you create a 2048 tile.
- Keep going to reach even higher numbers!

# Future Improvements
- Add best score tracking (using local storage).
- Add touch controls for mobile play.
- Add animations for smoother merges.
