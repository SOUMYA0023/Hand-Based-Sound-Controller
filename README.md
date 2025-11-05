# 🎚️ Hand-Based Sound Controller  
### Webcam Volume Control Using Hand Gestures

**Created by: Soumya Suman Kar**

Control your **system's master volume** using **hand gestures** — powered by **MediaPipe**, **OpenCV**, and **PyCaw** (for Windows). This innovative project enables intuitive, touchless audio control through computer vision and hand tracking technology.

---

## 🚀 Features
- ✌️ Raise **index + middle fingers** to enable volume control  
- 📈 Move fingers apart to **increase volume**, bring them closer to **decrease volume**  
- 🎥 Real-time webcam feed with visual indicators:
  - Connection line between fingertips  
  - Center circle marker  
  - Vertical volume bar with percentage display
- 🎯 Smooth volume transitions using exponential smoothing
- 🖥️ FPS counter for performance monitoring
- 🔄 Mirror-flipped display for intuitive control  

---

## 🖥️ Requirements
- **Python 3.8+** (tested with Python 3.12.5)
- **Webcam** (integrated or external)
- **Windows OS** (for actual system volume control via PyCaw)

> 💡 **Note for macOS/Linux users**: The hand tracking and visual feedback will work perfectly, but system volume control requires Windows. Use `--no-audio` flag for demo mode on non-Windows platforms.

---

## ⚙️ Installation

### Windows Installation

1. **Clone the repository:**
   ```powershell
   git clone <repository-url>
   cd Hand-Based-Sound-Controller-main
   ```

2. **Create and activate a virtual environment (recommended):**
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

### macOS/Linux Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Hand-Based-Sound-Controller-main
   ```

2. **Create and activate a virtual environment (recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies (excluding Windows-only packages):**
   ```bash
   pip3 install opencv-python mediapipe numpy
   ```

---

## ▶️ Usage

### Windows (Full Volume Control)
```powershell
python main.py
```

### macOS/Linux (Demo Mode)
```bash
python3 main.py --no-audio
```

### Command Line Options
- `--camera <index>`: Specify camera index (default: 0)
- `--no-audio`: Run in demo mode without system volume control

### How to Use
1. Launch the application using the command above
2. Position your hand in front of the webcam
3. Raise your **index and middle fingers** (peace sign ✌️)
4. **Increase volume**: Move fingers apart
5. **Decrease volume**: Bring fingers closer together
6. Press **ESC** to exit the application

---

## 🧠 Colab Notes
> ⚠️ Colab cannot access your local audio system (PyCaw).  
> You can still run a **hand tracking demo** visually, but volume changes won’t affect your device.

### 📸 Colab Webcam Snippet
```python
# Install dependencies
!pip install mediapipe opencv-python

from IPython.display import display, Javascript
from google.colab.output import eval_js
from base64 import b64decode, b64encode
import cv2, numpy as np

def take_photo(filename='photo.jpg', quality=0.8):
  js = Javascript("""
  async function takePhoto(quality) {
    const div = document.createElement('div');
    const video = document.createElement('video');
    const stream = await navigator.mediaDevices.getUserMedia({video: true});
    document.body.appendChild(div);
    div.appendChild(video);
    video.srcObject = stream;
    await video.play();
    var canvas = document.createElement('canvas');
    canvas.width = video.videoWidth;
    canvas.height = video.videoHeight;
    canvas.getContext('2d').drawImage(video, 0, 0);
    const dataUrl = canvas.toDataURL('image/jpeg', quality);
    stream.getTracks().forEach(track => track.stop());
    return dataUrl;
  }
  takePhoto(%f).then(dataUrl => {console.log(dataUrl);})();
  """ % quality)
  display(js)

# ⚠️ Note:
# Continuous real-time OpenCV pipelines may not work stably in Colab.
# Use this snippet only for short gesture demos.
```

---

## 🛠️ Troubleshooting

### Common Issues

**Webcam not detected / black screen:**
- Try different camera indices: `python main.py --camera 1`
- Ensure no other application is using the webcam
- Check camera permissions in system settings

**PyCaw import fails (Windows):**
- Ensure you're running on Windows OS
- Verify `pycaw` and `comtypes` are installed: `pip install pycaw comtypes`
- Try reinstalling dependencies

**Hand not detected:**
- Ensure good lighting conditions
- Keep hand within frame and at reasonable distance
- Try adjusting camera angle

**Volume changes are jerky:**
- Adjust the smoothing factor (`alpha`) in `main.py` (line 58)
- Modify `MIN_DIST` and `MAX_DIST` calibration values (lines 61-62)

**Low FPS:**
- Close other resource-intensive applications
- Reduce video resolution in code if needed
- Ensure your system meets minimum requirements

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs and issues
- Suggest new features
- Submit pull requests
- Improve documentation

## 👨‍💻 Author

**Soumya Suman Kar**
- Creator and sole developer of this project
- Passionate about computer vision and human-computer interaction

## 🌟 Support

💡 Feel free to **fork** this repo, modify, and experiment — but please **don't just copy and re-upload** it as your own.  
Show support by giving the repo a ⭐ if it helped you!

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

You're free to use, modify, and share this project responsibly with proper credit to the original author.

---

**Made with ❤️ by Soumya Suman Kar**
