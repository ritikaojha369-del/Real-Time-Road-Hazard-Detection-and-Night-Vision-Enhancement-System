# 🚗 Real-Time Road Hazard Detection and Night Vision Enhancement System

## 📌 Overview
Road accidents often occur due to poor visibility, damaged road surfaces, and delayed driver reaction. Detecting hazards such as potholes, cracks, and speed breakers in real time can significantly improve road safety.

This project presents a **low-cost embedded vision system** capable of real-time road hazard detection along with night vision enhancement using **classical computer vision techniques**. The system runs efficiently on compact hardware without requiring GPUs or deep learning frameworks.

---

## ❗ Problem Statement
Existing road monitoring and ADAS solutions:

- Require high computational resources  
- Consume significant power  
- Are expensive for large-scale deployment  
- Perform poorly in low-light environments without additional sensors  

👉 Therefore, a computationally efficient and affordable system is needed to detect road hazards and enhance visibility under varying lighting conditions.

---

## 🎯 Objectives
- Design a real-time road hazard detection system using an embedded platform  
- Detect potholes, cracks, and speed breakers using image processing  
- Implement night vision enhancement for low-light environments  
- Estimate motion and predict potential collision risks  
- Achieve real-time performance without GPU acceleration  

---

## ⚙️ Methodology

The system follows a structured processing pipeline:

### 1️⃣ Image Acquisition
- Capture video frames using a CSI-based camera connected to an embedded processor.

### 2️⃣ Preprocessing
- Select Region of Interest (ROI) focusing on road surface  
- Convert image to HSV color space for brightness manipulation  

### 3️⃣ Night Vision Enhancement
- Brightness amplification (hyper-gain processing)  
- CLAHE (Contrast Limited Adaptive Histogram Equalization) for contrast improvement  

### 4️⃣ Road Surface Analysis
- Texture analysis using statistical variance  
- Edge detection using Canny and Sobel operators  

### 5️⃣ Feature Extraction & Classification
- Contour extraction and geometric analysis  
- Hazard classification based on shape:
  - Long thin → Cracks  
  - Flat wide → Speed breakers  
  - Irregular → Potholes  

### 6️⃣ Motion Analysis
- Dense Optical Flow for motion tracking  
- Time-To-Collision (TTC) estimation for risk prediction  

---

## 🧩 System Block Diagram
![WhatsApp Image 2026-02-17 at 9 41 53 PM](https://github.com/user-attachments/assets/72610340-7c42-42fe-85a1-eb3b025f5cc6)

---

## 🖥️ Hardware Requirements
- Raspberry Pi 5  
- CSI Pi Camera (OV5647 Sensor)  
- Power Supply & Storage Module  

---

## 💻 Software Requirements
- Embedded Linux OS  
- Python  
- OpenCV  
- NumPy  
- libcamera  
- GStreamer  

---

## ✅ Expected Outcomes
- Real-time road hazard detection  
- Enhanced night-time visibility  
- Stable performance at ~20–30 FPS  
- Reduced computational and power requirements  
- Deployable low-cost ADAS prototype  

---

## 🚀 Applications
- Advanced Driver Assistance Systems (ADAS)  
- Smart surveillance vehicles  
- Autonomous navigation research  
- Road condition monitoring  
- Intelligent transportation systems  

---

## ⭐ Advantages
- Low-cost implementation  
- GPU-free processing  
- Real-time performance  
- Works in both day and night conditions  
- Lightweight and energy efficient  

---

## 🔮 Future Scope
- Integration with vehicle alert or braking systems  
- GPS-based hazard mapping  
- Sensor fusion with radar or ultrasonic modules  
- Hybrid deployment with edge AI accelerators  

---

## 🏁 Conclusion
This project demonstrates that reliable road hazard detection can be achieved using optimized classical computer vision algorithms on embedded hardware. By combining image enhancement, texture analysis, and motion estimation, the system provides a scalable and cost-effective solution for modern ADAS applications.

---

## 📄 License
This project is intended for research and educational purposes.

---

## 👩‍💻 Author
Developed as part of embedded vision and intelligent transportation research.
