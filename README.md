

## 🚀 Features

- **Real-time Face Detection**: Using YuNet model for accurate face detection
- **Advanced Face Recognition**: Using SFace model for high-accuracy face recognition
- **Multiple Input Sources**: Support for images, videos, and live webcam feed
- **Interactive Jupyter Notebook**: Step-by-step execution with visual feedback
- **Batch Processing**: Process multiple images to build face database
- **Video Analysis**: Face recognition in video files
- **Live Recognition**: Real-time face recognition via webcam

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8 or later** (Python 3.9+ recommended)
- **Webcam** (for real-time recognition)
- **Git** (for cloning the repository)

## 🛠️ Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/face-recognition-sface.git
cd face-recognition-sface
```

### Step 2: Create Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv face_recognition_env

# Activate virtual environment
# On Windows:
face_recognition_env\Scripts\activate
# On macOS/Linux:
source face_recognition_env/bin/activate
```

### Step 3: Install Dependencies

```bash
# Install all required packages
pip install -r requirements.txt
```

### Step 4: Verify Installation

```bash
# Test if OpenCV is working with ONNX support
python -c "import cv2; print('OpenCV version:', cv2.__version__)"
```

## 📁 Project Structure

```
face-recognition-sface/
├── models/                          # Pre-trained ONNX models
│   ├── face_detection_yunet_2023mar.onnx
│   ├── face_recognizer_fast.onnx
│   └── face_recognition_sface_2021dec.onnx
├── images/                          # Training images (298 images)
│   ├── monica (1).jpg
│   ├── chandler (1).jpeg
│   └── ... (more face images)
├── videos/                          # Test videos
│   ├── friends.mp4
│   ├── friends2.mp4
│   ├── friends3.mp4
│   ├── friends4.mp4
│   └── gang.mp4
├── assets/                          # Demo assets
│   ├── demo_video.mp4
│   ├── demo.gif
│   └── icon.jpg
├── output/                          # Generated output (auto-created)
├── main.py                          # Main Python script
├── main.ipynb                       # Jupyter notebook
├── sf_face_recognizer.py            # SFace recognizer class
├── yunet_face_detector.py           # YuNet detector class
├── requirements.txt                 # Python dependencies
└── README.md                        # This file
```

## 🎯 Usage

### Option 1: Run Python Script

```bash
python main.py
```

**What it does:**
1. Loads face detection and recognition models
2. Processes all images in `images/` folder to build face database
3. Runs face recognition on `videos/friends4.mp4`
4. Starts real-time webcam face recognition

### Option 2: Use Jupyter Notebook

```bash
# Start Jupyter notebook
jupyter notebook main.ipynb
```

**Interactive execution:**
- Run cells step by step
- Modify parameters in real-time
- Visual feedback for each step

### Option 3: Use SFace Recognizer Class

```bash
python sf_face_recognizer.py
```

## 🎮 Controls

- **Press 'q'** to quit video/webcam display
- **Close window** to exit the application

## 📊 Expected Output

### Visual Indicators:
- **Red bounding boxes** around detected faces
- **Green text labels** showing recognized names
- **"unknown" labels** for unrecognized faces
- **Confidence scores** displayed with names

### Performance:
- **Fast processing** of training images
- **Smooth video playback** with real-time recognition
- **High accuracy** face recognition (when faces match training data)

## 🔧 Configuration

### Adjust Recognition Threshold

In `main.py` or `main.ipynb`, modify the threshold:

```python
thresh = 0.5  # Default threshold
# Lower values = more sensitive (might have false positives)
# Higher values = more strict (might miss some faces)
```

### Change Video File

```python
video_path = "videos/friends4.mp4"  # Change to your video file
```

### Modify Training Images

- Add your own face images to the `images/` folder
- Use clear, front-facing photos for best results
- Supported formats: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.gif`, `.tiff`

## 🚨 Troubleshooting

### Common Issues:

#### 1. "Can't read ONNX file" Error
```bash
# Ensure you're in the correct directory
cd face-recognition-sface
# Check if models exist
ls models/
```

#### 2. "No module named 'numpy'" Error
```bash
# Install dependencies
pip install -r requirements.txt
```

#### 3. Webcam Not Working
- Check if webcam is connected and not used by other applications
- Try changing camera index: `cv2.VideoCapture(1)` instead of `cv2.VideoCapture(0)`

#### 4. Poor Recognition Accuracy
- Add more training images of the same person
- Use high-quality, well-lit photos
- Ensure faces are clearly visible and front-facing
- Adjust the recognition threshold

#### 5. Jupyter Notebook Issues
```bash
# Install Jupyter if not already installed
pip install jupyter notebook
# Start Jupyter
jupyter notebook
```

## 📈 Performance Tips

1. **Training Images**: Use 3-5 high-quality images per person for best results
2. **Image Quality**: Ensure good lighting and clear face visibility
3. **Face Angle**: Front-facing photos work best
4. **Threshold Tuning**: Adjust recognition threshold based on your needs
5. **Hardware**: GPU acceleration available for TensorFlow (optional)

## 🔬 Technical Details

### Models Used:
- **YuNet**: Face detection model (ONNX format)
- **SFace**: Face recognition model (ONNX format)

### Key Technologies:
- **OpenCV**: Computer vision library
- **ONNX**: Model format for cross-platform deployment
- **NumPy**: Numerical computing
- **TensorFlow**: Machine learning framework

### Recognition Process:
1. **Face Detection**: YuNet detects faces in input
2. **Face Alignment**: Faces are aligned and cropped
3. **Feature Extraction**: SFace extracts facial features
4. **Feature Matching**: Cosine similarity comparison
5. **Recognition**: Threshold-based face identification

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) for face detection
- [SFace](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface) for face recognition
- [OpenCV](https://opencv.org/) for computer vision capabilities

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Troubleshooting](#-troubleshooting) section
2. Search existing [Issues](https://github.com/your-username/face-recognition-sface/issues)
3. Create a new issue with detailed description
4. Contact: [your-email@example.com](mailto:your-email@example.com)

## 🎥 Demo

Watch the system in action:

![Face Recognition Demo](assets/demo.gif)

[Download Demo Video](assets/demo_video.mp4)

---

**Happy Face Recognizing! 🎭**