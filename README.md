# Blade Runner Photo Analyzer

A web-based recreation of Deckard's photo analysis machine from the 1982 film *Blade Runner*. This application allows you to upload and analyze photos using voice commands, just like Deckard did in his apartment.

![Blade Runner Photo Analyzer](app_screenshot.jpg)
*The application in action with the default Dubai construction site photo loaded*

## 🌐 Live Demo

**Try it now!** The application is hosted on GitHub Pages and can be accessed directly in your browser:

🔗 **[Launch Blade Runner Photo Analyzer](https://sitrucp.github.io/bladerunner_photo_scan/)**

No installation required - just click the link above and start analyzing photos with voice commands immediately!

## 🎬 Inspiration

In *Blade Runner*, Rick Deckard uses a sophisticated photo analysis device called the "Esper Machine" to examine photographs. He can zoom, pan, rotate, and enhance specific areas of images using voice commands like "enhance 224 to 176" and "go right". This project recreates that cinematic experience in a modern web browser.

## ✨ Features

### Voice-Controlled Analysis
- **"Enhance"** - Stepped zoom with cinematic timing
- **"Enhance 224 to 176"** - Precise coordinate-based zooming
- **"Go right/left/up/down"** - Continuous panning motion
- **"Move in/Pull out"** - Zoom in/out with voice control
- **"Stop"** - Halt any ongoing motion
- **"Center"** - Reset view to center
- **"Hard copy"** - Save screenshot
- **"Analyze objects"** - AI-powered object detection
- **"Highlight [object]"** - Focus on specific detected objects

### Visual Effects
- **CRT Monitor Effect** - Authentic retro display with scanlines
- **Grid Overlay** - Coordinate system matching the movie
- **Telemetry Display** - Real-time zoom, NS, and EW coordinates
- **Cinematic Audio** - Beeps and clicks during operations
- **Blade Runner UI** - Dark cyberpunk aesthetic with cyan accents

### Default Content
- **Pre-loaded Photo** - Dubai construction site image ready for immediate analysis
- **Replaceable** - Upload your own photos to analyze any image

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome recommended for best voice recognition)
- Microphone for voice commands
- No installation required - runs entirely in the browser

### Installation
1. Clone or download this repository
2. Open `index.html` in your web browser
3. Allow microphone access when prompted
4. Start analyzing photos with voice commands!

### Quick Start
1. The application loads with a default Dubai construction site photo
2. Click "VOICE (TOGGLE)" to enable voice recognition
3. Try saying "enhance" to see the stepped zoom effect
4. Say "go right" to pan the image
5. Say "analyze objects" to detect objects in the photo
6. Upload your own photo using "UPLOAD PHOTO" button

## 🎮 Controls

### Voice Commands
- **"enhance"** - Stepped zoom in
- **"enhance [number] to [number]"** - Zoom to specific coordinates
- **"go right/left/up/down"** - Pan in direction
- **"move in"** - Continuous zoom in
- **"pull out"** - Continuous zoom out
- **"stop"** - Stop all motion
- **"center"** - Reset to center
- **"hard copy"** - Save screenshot
- **"analyze objects"** - Run AI object detection
- **"highlight [object name]"** - Focus on specific object

### Keyboard Shortcuts
- **Arrow Keys** - Pan image
- **+/-** - Zoom in/out
- **R** - Rotate 5 degrees
- **E** - Quick enhance (stepped zoom)

### Mouse Controls
- **Upload Photo** - Click "UPLOAD PHOTO" to load your own images
- **Reset View** - Click "RESET VIEW" to return to original state
- **Toggle CRT** - Click "TOGGLE CRT" to enable/disable scanline effect

## 🛠️ Technology Stack

### Frontend
- **HTML5 Canvas** - High-performance image rendering
- **CSS3** - Cyberpunk styling with gradients and effects
- **Vanilla JavaScript** - No frameworks, pure performance

### AI & Machine Learning
- **TensorFlow.js** - Client-side machine learning
- **COCO-SSD Model** - Real-time object detection
- **Web Speech API** - Voice recognition and synthesis

### Audio
- **Web Audio API** - Cinematic sound effects
- **Oscillator Synthesis** - Authentic beeps and clicks

## 📁 Project Structure

```
bladerunner_photo_scan/
├── index.html              # Main application file
├── dubai_construction_site.jpg  # Default photo
├── README.md               # This file
├── archive/                # Development files
└── documentation/          # Project documentation
```

## 🎨 Customization

### Speed Settings
The application includes tunable speed constants for cinematic timing:

```javascript
const SPEED = {
  STUTTER_MS: 1000,           // Stepped zoom timing
  MOTION_INTERVAL_MS: 1000,   // Continuous motion timing
  PAN_PX_PER_TICK: 20,        // Pan speed
  ZOOM_STEP_PER_TICK: 0.10,  // Zoom increment
  ENHANCE_STEPS: 8,           // Hero move steps
  ENHANCE_TOTAL_MS: 8000      // Hero move duration
};
```

### Visual Effects
- **CRT Effect** - Toggle scanlines and phosphor glow
- **Grid Overlay** - Coordinate system display
- **Color Scheme** - Cyberpunk cyan and dark theme

## 🔧 Browser Compatibility

- **Chrome** - Full support (recommended)
- **Firefox** - Full support
- **Safari** - Full support
- **Edge** - Full support

**Note**: Voice recognition works best in Chrome due to Google's speech recognition API.

## 🎯 Use Cases

- **Photo Analysis** - Examine details in uploaded images
- **Object Detection** - Identify and highlight objects automatically
- **Cinematic Experience** - Recreate the Blade Runner atmosphere
- **Accessibility** - Voice-controlled interface for hands-free operation
- **Education** - Demonstrate AI object detection in an engaging way

## 🤝 Contributing

This project is open for contributions! Areas for improvement:
- Additional voice commands
- More visual effects
- Enhanced object detection
- Mobile responsiveness
- Additional default photos

## 📄 License

This project is inspired by the 1982 film *Blade Runner* and is created for educational and entertainment purposes.

## 🙏 Acknowledgments

- **Ridley Scott** - Director of *Blade Runner* (1982)
- **Philip K. Dick** - Author of "Do Androids Dream of Electric Sheep?"
- **TensorFlow.js Team** - For the excellent machine learning framework
- **Web Speech API** - For enabling voice interaction

---

*"More human than human is our motto."* - Tyrell Corporation

Experience the future of photo analysis, just like Deckard did in 2019 Los Angeles.
