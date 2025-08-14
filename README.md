# Kaboom.js Platform Game

A simple 2D platform game built with Kaboom.js featuring square shapes and platform jumping mechanics.

## 🎮 Game Description

This is a minimalist platform game where you control a red square character that can move left/right and jump on various green platforms. The game uses simple geometric shapes instead of sprites, creating a clean, retro aesthetic.

## 🎯 Features

- **Simple Controls**: Move with arrow keys or WASD, jump with W or Spacebar
- **Physics-Based Movement**: Realistic gravity and jumping mechanics
- **Multiple Platforms**: Navigate through various platform levels
- **Camera System**: Camera follows the player horizontally
- **Visual Feedback**: Player color changes when jumping vs grounded
- **Responsive Design**: Game canvas is centered and styled
- **Safety Reset**: Player respawns if they fall off the screen

## 🕹️ Controls

| Key | Action |
|-----|--------|
| `A` or `←` | Move Left |
| `D` or `→` | Move Right |
| `W` or `Space` | Jump |

## 🚀 How to Play

1. Open `kaboom_platform_game.html` in your web browser
2. Use the controls to move your red square character
3. Jump between the green platforms
4. Try to reach higher platforms and explore the level
5. If you fall off the screen, you'll automatically respawn

## 🛠️ Technical Details

- **Engine**: Kaboom.js (v3000)
- **Language**: HTML5 + JavaScript
- **Rendering**: Canvas-based 2D graphics
- **Physics**: Built-in Kaboom.js physics system

### Game Elements

- **Player**: Red square (32x32 pixels)
- **Platforms**: Green rectangles of varying sizes
- **Ground**: Brown base platform
- **Background**: Sky blue color scheme

### Game Mechanics

- **Movement Speed**: 200 pixels/second
- **Jump Force**: 600 pixels
- **Gravity**: 1600 pixels/second²
- **Screen Size**: 800x600 pixels

## 📁 Project Structure

```
Game/
├── kaboom_platform_game.html    # Main game file
├── create an html + javascript game using k.txt    # Project requirements
└── README.md                    # This file
```

## 🌐 Running the Game

### Option 1: Local File
Simply double-click `kaboom_platform_game.html` to open it in your default web browser.

### Option 2: Web Server
For the best experience, serve the file through a local web server:

**Using Python 3:**
```bash
python -m http.server 8000
```

**Using Node.js (http-server):**
```bash
npx http-server
```

Then navigate to `http://localhost:8000/kaboom_platform_game.html`

## 🎨 Customization

The game can be easily customized by modifying the following constants in the JavaScript code:

- **Colors**: Change `PLAYER_COLOR`, `PLATFORM_COLOR`, and `GROUND_COLOR`
- **Physics**: Adjust `MOVE_SPEED`, `JUMP_FORCE`, and gravity settings
- **Platforms**: Modify the `platforms` array to change level layout
- **Screen Size**: Update the `width` and `height` in the kaboom initialization

## 🔧 Dependencies

- **Kaboom.js**: Loaded via CDN (`https://unpkg.com/kaboom@3000/dist/kaboom.js`)
- **Modern Web Browser**: Supports HTML5 Canvas and ES6 JavaScript

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements or new features!

## 🐛 Known Issues

None currently. If you find any bugs, please report them!

---

**Enjoy the game!** 🎮
