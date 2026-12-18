

# Spidey Web Shooter

A Spider-Man game projected onto a wall, played with your actual hands.

When the semester ended I turned the wall of my NYC apartment into a Spider-Man game, timed with the new Spider-Verse trailer. Spiders come at you, obstacles get in the way, and you shoot webs by moving your hands, no controller needed.

## How it works

- A **projector** throws the game onto a wall, so the wall is the screen.
- A **webcam** watches you. **MediaPipe** hand tracking finds your hands in the camera feed.
- **TouchDesigner** runs the game: it turns your hand movements into web shots, spawns spiders and obstacles, and adds the explosions and Spider-Verse-style visuals.
- **Python** inside TouchDesigner handles the game logic.

If you haven't used TouchDesigner, it's a visual programming tool for real-time graphics. Instead of writing everything as code, you connect boxes ("operators") that each do one job (camera input, hand tracking, drawing, effects), and the picture updates live.

## Running it

1. Install [TouchDesigner](https://derivative.ca/download). The free non-commercial version works.
2. Get the MediaPipe TouchDesigner plugin, which provides the hand tracking.
3. Open `spidey-web-shooter.toe`.
4. Pick your webcam as the input and send the output to a projector, or just your screen.
5. Stand in front of the camera and start shooting.

## Built with

TouchDesigner · Python · MediaPipe hand tracking · a projector and a webcam

Made by [Maitri Mudumbi](https://www.linkedin.com/in/maitri-mudumbi-a7a45531b/).
