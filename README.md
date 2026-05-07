# fadigue-detector

📌 About the Project

This system utilizes Computer Vision and Machine Learning techniques to monitor drivers in real-time, detecting signs of drowsiness and lack of attention. The primary goal is to enhance road safety through a low-cost system that can be executed on conventional hardware (webcams).
Key Features:

    Drowsiness Detection: Monitoring prolonged eye closure (EAR) and frequent yawning (MAR).

    Distraction Detection: Analysis of head pose and gaze deviation.

    Preventive Alerts: Immediate auditory and visual warnings upon detecting risky behavior.

    Real-Time Processing: Optimized pipeline for low latency.

🛠️ Technical Architecture

The system was designed following a Feature Extraction approach, ensuring agility and reducing lighting bias.
1. Pre-processing (OpenCV)

Conversion to grayscale, brightness adjustment, and application of smoothing filters (Blur) to reduce noise from the capture.
2. Facial Landmarks Extraction (MediaPipe)

Utilization of the Face Mesh model to locate 468 3D facial points, allowing for precise geometric analysis of the face.
3. Geometric Metrics

    EAR (Eye Aspect Ratio): The ratio between the height and width of the eyelids.

    MAR (Mouth Aspect Ratio): Measurement of mouth opening to detect yawns.

4. Intelligence and Classification

Application of PCA (Principal Component Analysis) for dimensionality reduction and SVM (Support Vector Machine) to classify states of alertness vs. fatigue, following the methodologies presented by Prof. Dr. Jaime Leite Filho.
🚀 How to Run
Prerequisites

    Python 3.9 or higher

    Functional Webcam

Installation

    Clone the repository:
    Bash

    git clone https://github.com/user/drowsiness-detector.git

    Install dependencies:
    Bash

    pip install opencv-python mediapipe numpy scipy scikit-learn

    Run the system:
    Bash

    python main.py

📊 Evaluation Methodology

The model is validated using the academic dataset YawDD (Yawning Detection Dataset). The metrics used are:

    Precision and Recall (via Confusion Matrix).

    Response Latency: The system aims for an alert time of less than 1.5 seconds.
