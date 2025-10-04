# Whack-a-Mole (Simple HTML Game)

This is a lightweight browser-based game built entirely with HTML, CSS,
and JavaScript. No frameworks or external libraries are required.

## 🎮 How to Play

-   Click the **Start** button (or press the **Space bar**) to begin a
    30-second round.
-   A mole will randomly pop up from one of the 9 holes.
-   Tap/click the mole as fast as you can to score points.
-   Your current score, time left, and best score are displayed at the
    top.
-   When the timer reaches 0, the game ends and your best score is saved
    in your browser's local storage.

## 🛠️ Features

-   Responsive 3x3 grid game board.
-   Smooth animations for mole appearance/disappearance.
-   Score tracking and local best score persistence.
-   Accessible controls (keyboard start, focusable holes).
-   Simple and modern design with CSS variables.

## 🚀 Getting Started

1.  Copy the code from `index.html` into a new file.
2.  Save it as `whack-a-mole.html` (or any name you prefer).
3.  Open the file in your web browser.
4.  Start playing!

## 🖥️ Controls

-   **Mouse / Touch** → Click or tap on the mole to whack it.
-   **Keyboard** → Press **Space** to start/restart the game.

## 📂 File Structure

This project is just a single HTML file:

    whack-a-mole.html

All HTML, CSS, and JavaScript are embedded inside it for simplicity.

## 🔧 Customization

-   Adjust the game duration by modifying `timeLeft = 30;` in the
    script.
-   Change mole speed by tweaking the random durations inside
    `showMole()`.
-   Update CSS variables (`--bg`, `--mole`, `--accent`) to reskin the
    theme.

## 📜 License

This project is free to use, modify, and share for personal or
educational purposes.
