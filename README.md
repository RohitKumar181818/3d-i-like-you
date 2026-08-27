# 3D I Like You 💕

A magical, interactive 3D love declaration experience built with **Three.js**. Express your feelings with a stunning animated heart, particle bursts, and immersive visual effects!

## ✨ Features

- **3D Animated Heart** – Pulsing, glowing heart with realistic lighting and materials
- **Interactive Controls**
  - Drag to rotate the 3D scene
  - Click anywhere to trigger a love burst animation
  - Customizable name display
- **Particle Effects** – Background floating particles + burst animations on click
- **Theme Customizer** – Switch between Pink, Violet, and Cyan color schemes
- **Sound Effects** – Built-in synthesized chime sounds (Web Audio API)
- **Fully Responsive** – Works seamlessly on desktop and mobile devices
- **No Dependencies** – Self-contained single HTML file (CDN-hosted libraries only)

## 🚀 Quick Start

### Option 1: Online (Recommended)
Visit your live GitHub Pages link:
```
https://RohitKumar181818.github.io/3d-i-like-you/
```

### Option 2: Local Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com/RohitKumar181818/3d-i-like-you.git
   cd 3d-i-like-you
   ```

2. **Open in browser:**
   - Simply double-click `index.html` or
   - Use a local server:
     ```bash
     python -m http.server 8000
     # Then open http://localhost:8000
     ```

## 🎮 How to Use

| Action | Effect |
|--------|--------|
| **Drag mouse** | Rotate the 3D heart |
| **Click anywhere** | Burst love particles + sound |
| **💥 Love Burst button** | Manual particle burst |
| **✏️ Change Name** | Customize the display text |
| **🔊 Sound button** | Toggle audio on/off |
| **Color dots** | Switch between 3 themes |

## 🛠️ Technology Stack

- **Three.js** – 3D graphics and WebGL rendering
- **OrbitControls** – Mouse-based 3D camera control
- **Web Audio API** – Synthesized sound effects (no external audio files)
- **CSS3** – Glassmorphism UI with backdrop blur
- **Vanilla JavaScript** – No frameworks needed

## 📁 File Structure

```
3d-i-like-you/
├── index.html          # Complete single-file application
└── README.md           # This file
```

## 🎨 Customization

### Change the Main Text
Edit line in `index.html`:
```html
<h1 id="hero-title">I Like You ❤️</h1>
```

### Adjust Heart Size
Find the scale values (line ~180):
```javascript
mainHeart.scale.set(3, -3, 3);  // Change 3 to larger/smaller values
```

### Modify Particle Colors
Look for theme definitions (line ~330):
```javascript
const themes = {
    pink: { heart: 0xff1053, light: 0xff2e78, ring: 0xff69b4 },
    violet: { heart: 0x9b51e0, light: 0xb967ff, ring: 0xd580ff },
    cyan: { heart: 0x00d2ff, light: 0x00f2fe, ring: 0x80d0c7 }
};
```

## 🌐 Deploy to GitHub Pages

1. Go to your repository settings
2. Navigate to **Pages** section
3. Select **Deploy from a branch**
4. Choose `main` branch and `/root` folder
5. Save – your site will be live in ~1 minute!

🔗 Access at: `https://RohitKumar181818.github.io/3d-i-like-you/`

## 📱 Browser Support

- Chrome/Edge ✅
- Firefox ✅
- Safari ✅
- Mobile browsers ✅ (works with touch/drag)

## 🔊 Audio Features

- **Synthesized Chime** – No external audio files needed
- **Web Audio API** – Generates sine-wave frequency sweep (D5 → A5)
- **Toggle** – Sound can be disabled via UI button
- **Auto-Resume** – Handles browser audio permissions

## 🎯 Perfect For

- 💌 Love confessions
- 💑 Anniversaries & special occasions
- 🎉 Romantic surprises
- 🎨 Creative projects & portfolios
- 📱 Social media posts (embed as link)

## 🤝 Contributing

Found a bug or want to add features? Feel free to:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## 📝 License

This project is open source and available under the MIT License.

## 💡 Tips

- Use this as a unique way to express your feelings! 💕
- Share the link with someone special
- Customize the name and colors to match their personality
- Works great on mobile – send as a link and let them interact!

---

**Made with ❤️ by RohitKumar181818**

*May your feelings be as magical as this experience! ✨*