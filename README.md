# AI-Based Women's Safety Surveillance Platform

An AI-powered surveillance platform designed to identify potential safety threats through real-time video monitoring, recorded video analysis, behavioural analysis, and audio processing. The system integrates multiple AI/ML techniques to facilitate threat detection, automated alerts, and incident monitoring.

## 1. Project Overview

The proposed system combines Computer Vision, Deep Learning, and Audio Analysis to monitor surveillance footage and identify potentially suspicious activities.

It provides two modes of surveillance:

- **Live Webcam Analysis:** Analyses live camera footage for real-time detection.
- **Video Upload Analysis:** Allows users to upload recorded videos for analysis.

The system displays detection results using coloured bounding boxes, generates alarm sounds, sends notifications, and stores incident information in cloud storage for further analysis and visualization.

## 2. Key Features

- **Live Surveillance:** Real-time monitoring through webcam/CCTV camera input.
- **Video Analysis:** Upload and analyse pre-recorded surveillance videos.
- **Object Detection:** Identifies individuals and relevant objects in video frames.
- **Behaviour Analysis:** Analyses movements to identify potentially aggressive or suspicious behaviour.
- **Audio Analysis:** Detects potential panic indicators such as screams, loud noises, and keywords like "help".
- **Visual Detection Indicators:** Displays red and green bounding boxes to distinguish detection categories.
- **Automated Alerts:** Generates alarm sounds and sends WhatsApp notifications, email alerts, and calls to designated authorities.
- **Cloud-Based Storage:** Stores relevant surveillance and incident data using Firebase.
- **Incident Heatmaps:** Visualizes incident hotspots based on recorded geographical information.
- **Hourly Incident Analytics:** Displays bar graphs to identify hours with higher reported incident frequency.

## 3. System Architecture

The system follows a pipeline consisting of data acquisition, preprocessing, AI/ML analysis, cloud storage, and alert generation.

### Proposed Block Diagram

![Proposed System Architecture]<img width="1217" height="653" alt="image" src="https://github.com/user-attachments/assets/078ebcc1-7c07-4389-8518-90dba1891f24" />


### System Workflow

1. Surveillance footage is acquired through live cameras or uploaded video files.
2. Input data undergoes preprocessing before being passed to the analysis components.
3. AI/ML models analyse visual, behavioural, and audio information.
4. Detection results are processed to identify potential safety threats.
5. Relevant incident information is stored in Firebase.
6. Alerts are generated through the configured notification channels.
7. Incident data is visualized through geographical heatmaps and hourly analytical charts.

## 4. Technologies Used

### Software Technologies

| Technology | Purpose |
|---|---|
| Python | Backend development and AI/ML integration |
| Flask | Backend application and API management |
| React.js | Interactive surveillance dashboard |
| Firebase | Cloud storage and data management |
| OpenCV | Video capture and frame processing |
| NumPy & Pandas | Data processing and analysis |
| SMTP | Email notifications |

### Hardware Requirements

| Component | Configuration |
|---|---|
| Processor | Intel Core i5 |
| RAM | 8 GB |
| Storage | 256 GB SSD |
| GPU | 4 GB VRAM |
| Input Devices | CCTV Cameras / Webcam |

## 5. AI/ML Models

The system integrates three AI/ML components for different types of analysis.

| Model | Function | Dataset Size | Reported AUC |
|---|---|---:|---:|
| CNN | Object Detection | 10,000 images | 0.89 |
| Bi-GRU | Behaviour Analysis | 40,000 images | 0.87 |
| DeepSpeech | Audio Analysis | 500 audio clips | 0.84 |

**Model Descriptions**

- **CNN (Convolutional Neural Network):** Used for visual analysis and object detection in surveillance footage.
- **Bi-GRU (Bidirectional Gated Recurrent Unit):** Used for analysing behavioural patterns and identifying potentially aggressive or suspicious movements.
- **DeepSpeech:** Used for audio analysis to identify potential panic indicators, including screams, loud noises, and relevant keywords.

*Note: Reported AUC values are project evaluation results. Refer to the model evaluation documentation for the corresponding evaluation methodology.*

## 6. System Outputs & Dashboard

The platform provides visual and analytical outputs to support surveillance monitoring.

### Live Webcam Detection

![Live Webcam Detection]<img width="753" height="493" alt="ss 1" src="https://github.com/user-attachments/assets/2dd6dca6-9655-44d2-a7cd-961dbd21ca3d" />


### Uploaded Video Analysis

![Video Analysis](screenshots/video_analysis.png)<img width="753" height="493" alt="s5" src="https://github.com/user-attachments/assets/f19eca83-40fe-43c3-bf2d-ff373fcd5a9c" />


### Surveillance Dashboard

![Dashboard](screenshots/dashboard.png)<img width="1876" height="993" alt="s1" src="https://github.com/user-attachments/assets/0830c7a4-8190-4a28-a43d-328fdcd9cb40" />


### Incident Heatmap

![Heatmap](screenshots/heatmap.png)<img width="1863" height="992" alt="s3" src="https://github.com/user-attachments/assets/f74b38fe-139f-4aef-88f8-d3fbde540140" />


### Hourly Incident Analysis

![Hourly Analysis](screenshots/hourly_analysis.png)<img width="1648" height="740" alt="s4" src="https://github.com/user-attachments/assets/8006564b-8c15-4a49-97b1-755cb4cdb479" />


## 7. Model Files & Dataset

Due to the large size of the trained model weights and datasets, these files are maintained separately from the GitHub repository.

The repository contains the source code, project documentation, architecture, and sample outputs.

The original datasets are not included in this repository.

## 8. Installation & Execution

### Prerequisites

- Python 3.x
- Node.js and npm
- Git
- Required trained model files
- Firebase configuration

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/AI-Womens-Safety-Surveillance.git

# Navigate to the project
cd AI-Womens-Safety-Surveillance

# Install Python dependencies
pip install -r backend/requirements.txt

# Start Flask backend
python backend/app.py
```

### Frontend Setup

```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Start React application
npm start
```

*Update the commands according to your actual project configuration and entry-point files.*

## 9. Limitations & Future Enhancements

- Improve model performance through additional training and validation.
- Enhance detection capabilities under different lighting and environmental conditions.
- Optimize real-time processing and reduce detection latency.
- Expand integration with emergency response systems.
- Improve dashboard analytics and incident visualization.

## 10. Project Information

**Project Domain:** Artificial Intelligence, Machine Learning, Computer Vision and Surveillance

**Primary Objective:** To develop an intelligent surveillance platform that supports potential threat identification, incident monitoring, and timely alert generation.

**Disclaimer:** This project is an academic/prototype surveillance solution. AI-generated detections may produce false positives or false negatives and should not be treated as verified emergencies without appropriate human review.

---

**Developed as an AI-based Women's Safety Surveillance Project.**
