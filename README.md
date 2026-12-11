# Last Bounce

Last Bounce is a browser-based survival game made using HTML, CSS, and JavaScript.

You should keep the ball bouncing with your paddle for as long as possible without letting it fall. Sounds easy, right? Well, the game gets harder as you play, and random events can make things even more unpredictable and funnn.

The goal is to survive, earn points, and beat your highest score.

## Features

### Gameplay
- Control the paddle to keep the ball in play.
- Bounce the ball off the walls and paddle.
- Earn points as you play.
- Start with three lives.
- The ball gets faster as time passes.
- Try to survive for as long as possible.

### Random Events

To make each round a little less predictable, the game includes different random events:

- **Speed Boost:** Increases the ball's speed.
- **Clone Event:** Creates additional balls.
- **Shrink Event:** Makes the paddle smaller.
- **Blackout:** Temporarily darkens the game.
- **Extra Life:** Gives you a chance to gain an additional life.

Some events are announced before they happen, so you get a little warning before things change.

### High Score
- Keeps track of your highest score.
- Saves your best score using local storage.
- Your record stays saved even after refreshing or reopening the browser.
- Displays a "NEW RECORD!" message when you beat your previous score.

### Pause Menu
- Pause the game whenever you need a break.
- Resume the game when you're ready.
- Restart the game directly from the pause menu.
- Includes a background blur effect while paused.

### Settings
The settings panel includes options for:
- Sound
- Music
- Ball Trail
- Screen Shake

### Other Details
- Random messages on the Game Over screen.
- Visual effects during certain events.
- Ball trail and screen shake effects.
- Custom fonts and background styling.

## Controls

| Key | Action |
|---|---|
| Left Arrow | Move paddle left |
| Right Arrow | Move paddle right |
| A | Move paddle left |
| D | Move paddle right |

## Game Over

The game ends when you run out of lives.

The Game Over screen shows your final score, time survived, and a randomly selected message. If you manage to beat your previous high score, you'll also get a "NEW RECORD!" announcement.

You can then choose to play again.

## Built With

- HTML5
- CSS3
- JavaScript
- HTML Canvas
- Local Storage
- Google Fonts

## Project Structure

```text
Last Bounce/
│
├── index.html
├── style.css
├── script.js
├── background.jfif
└── other game assets
```

## How to Run

1. Clone or download the repository.
2. Open the project folder in Visual Studio Code.
3. Run the project using a local development server, such as Live Server.
4. Open the game in your browser.
5. Click Play and see how long you can last!

## The Goal

Keep the ball bouncing, deal with whatever the game throws at you, and try to beat your personal best.

**How long can you survive?**

---

This project was built as a way to practise and improve my HTML, CSS, and JavaScript skills while creating something fun and interactive.
