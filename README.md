🎬 DVD Logo Bouncer

A simple, lightweight HTML-CSS-JS game that recreates the classic bouncing DVD logo screen. The logo changes color when it hits a wall — and you earn a point when it hits a corner!

Built entirely with HTML5 Canvas, no frameworks or libraries.

🚀 Features

🖥️ Retro DVD bouncing logo animation

🎨 Random color generation on each bounce

🟦 Clean and responsive HTML5 Canvas

🔄 Start / Restart button

📊 Counter that tracks corner hits

⚡ Smooth animation using requestAnimationFrame()

🎯 Fully customizable speeds, colors, styles

📁 Project Structure
index.html


Everything (HTML, CSS, JS) is in one file for simplicity.

▶️ How to Run

Just open index.html in any modern browser.
No setup, no installation, no server needed.

🧠 How It Works
1. Canvas Rendering

A rectangle labeled “DVD” is drawn using:

ctx.fillRect()
ctx.fillText()

2. Movement Logic

Every frame, the DVD logo’s position is updated:

dvd.x += dvd.xSpeed;
dvd.y += dvd.ySpeed;

3. Collision Detection

Edges are checked and velocity is reversed:

dvd.xSpeed = -dvd.xSpeed;
dvd.ySpeed = -dvd.ySpeed;

4. Corner Detection

If both X and Y collide at the same time, it's a corner hit.
The counter is updated on screen.

5. Color Randomization

Each bounce generates a new hex color:

getRandomColor()

6. Start / Restart Function

Randomizes position and speed, resets counter, then restarts the animation.

🔧 Customization

You can easily modify:

Feature	File	Variable
DVD size	index.html	dvd.width, dvd.height
Speed	index.html	dvd.xSpeed, dvd.ySpeed
Canvas size	index.html	<canvas width height>
Colors	index.html	getRandomColor()
Text	index.html	'DVD' inside fillText()
🧩 Possible Improvements

Add bouncing sound effects

Add multiple DVD logos

Make logo rotate or warp

Add difficulty settings (faster speed)

Add 90s CRT effect (scanlines, glow, blur)

Save high-score corner hits in localStorage

📜 License

Free to use for personal or educational projects.
