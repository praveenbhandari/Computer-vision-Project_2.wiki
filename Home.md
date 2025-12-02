# 🧠 Project 2 Proposal — Group 5
## **Computer Vision–Based Exercise Form Feedback System for Elderly Users**

---

## 🏁 Section 1: Goal Statement

The goal of this project is to develop a **real-time computer vision system** that helps **elderly users** perform physical exercises **safely and correctly** by monitoring their **body posture** and **movement form**.

The system will analyze live camera input, detect body joints, and provide **immediate feedback** when improper form is detected — especially during key exercises like **squats, lunges, and stretches**.

### 🩺 Problem Statement

Many older adults struggle with maintaining proper form while exercising, leading to potential **injuries** or **ineffective workouts**.  
Personal trainers are costly and not always accessible.

By using **lightweight, on-device pose estimation**, this system aims to serve as a **virtual fitness assistant**, capable of detecting form deviations and suggesting real-time corrections.

![Alt text](https://kemtai.com/wp-content/uploads/2022/12/65603fig.png)

🔗 **Reference:** [The Complete Guide to Human Pose Estimation](https://kemtai.com/blog/the-complete-guide-to-human-pose-estimation/)

---

## 📥 Section 1.1: Input

### **Input Type**
- Live camera feed (video) from a mobile device or webcam.
- Frames processed in real time to estimate **body keypoints**.

### **Operating Conditions / Constraints**
- **Lighting:** Adequate indoor lighting (e.g., living room or gym).
- **Background:** Minimal clutter; user fully visible in frame.
- **Camera Angle:** Waist height, front-facing within ±15°.
- **Frame Rate:** Minimum **30 FPS** for smooth tracking.
- **Distance:** Entire body in frame; 1.5–2.5 meters.
- **Clothing:** Contrasting colors for better visibility.

### **Example Input Frames**
- A person performing a squat in front of a smartphone.  
- A user stretching with full-body visibility.  
- A group of seniors performing gentle chair exercises.  

---

## 📤 Section 1.2: Output

### **On-Screen Overlays**
- Detected skeleton and keypoints (hips, knees, shoulders, ankles, etc.)

### **Form Evaluation Results**
- **Angle deviations:** “Knees are extending past toes”  
- **Alignment issues:** “Back not straight”

### **Feedback Modes**
1. **Visual Feedback:** Real-time prompts  
   _e.g._ “Adjust your stance”, “Straighten your back”.  
2. **Auditory Feedback:** Text-to-speech alerts  
   _e.g._ “Good form!”, “Please correct your knee angle”.  
3. **Summary Mode:** Post-workout report with metrics:  
   - Joint angles  
   - Symmetry  
   - Repetitions  

---

## ⚙️ Section 2: Development Platform and Target Device

- **Development Environment:** Android Studio with OpenCV & TensorFlow Lite  
- **Programming Languages:** Kotlin / Python (for model testing)

### **Vision Libraries**
- **MediaPipe BlazePose (Google):** Real-time 33-keypoint body tracking  
- **OpenCV 4.8.0:** Image processing and geometric computations  
- **Pose Model Alternatives:** HRNet, OpenPose (for benchmarking)

### **Target Environment**
- **Android API:** 31 (Android 12)  
- **Test Device:** Google Pixel 6a (Android 13)

---

## 🧩 Section 3: Algorithms

### 3.1 Overview
Main components:
1. Pose Estimation & Keypoint Detection  
2. Form Evaluation & Angle Analysis  
3. Feedback Generation & Display  

The system uses **pre-trained pose estimation models** and custom logic to evaluate correctness based on **joint angles** and **movement trajectories**.

---

### 3.2 Pose Estimation and Keypoint Detection

#### **Models Used**
- **BlazePose (Bazarevsky et al., 2020)**  
  - Lightweight CNN for mobile  
  - Detects 33 keypoints at 30+ FPS  
  - Two-stage pipeline: face detection + keypoint regression  
  - 📄 [Paper](https://arxiv.org/pdf/2006.10204.pdf)

- **HRNet (Sun et al., 2019)**  
  - Maintains high-resolution features  
  - Excellent spatial precision  
  - 📄 [Paper](https://openaccess.thecvf.com/content_CVPR_2019/papers/Sun_Deep_High-Resolution_Representation_Learning_for_Human_Pose_Estimation_CVPR_2019_paper.pdf)

- **OpenPose (Cao et al., 2019)**  
  - Bottom-up approach using **Part Affinity Fields (PAFs)**  
  - Enables **multi-person tracking**  
  - 📄 [Paper](https://arxiv.org/pdf/1812.08008.pdf)

---

### 3.3 Form Evaluation and Angle Analysis

The system computes **joint angles** and **alignment vectors** to quantify exercise form.

#### **Example Computations**
- **Squat Angle:** Knee flexion = hip–knee–ankle  
- **Back Alignment:** Deviation of shoulder–hip line from vertical  
- **Symmetry Check:** Compare left/right joint angles  

#### **Techniques**
- Vector math for angle computation  
- Temporal smoothing to avoid jitter  
- Threshold-based evaluation for feedback  

#### **Custom Heuristic Example**
```python
def knee_angle(hip, knee, ankle):
    v1 = hip - knee
    v2 = ankle - knee
    cos_angle = np.dot(v1, v2) / (np.linalg.norm(v1) * np.linalg.norm(v2))
    angle = np.degrees(np.arccos(cos_angle))
    return angle
```
---
## 📱 Section : GUI Interface

#### Interface 1: Main Camera View
- Live video feed with detected skeleton overlay.
- “Start Exercise” button.
- Option toggles for Audio Feedback and Workout Type (Squat, Lunge, Stretch).<br/>
![WhatsApp Image 2025-12-01 at 10 07 59 PM](https://github.com/user-attachments/assets/d55dd6d9-729a-4560-ab47-cf0a80885ed7)

#### Interface 2: Feedback View
- Real-time colored joint lines (green = correct, red = incorrect).
- Pop-up hints (“Straighten your spine”).<br/>
![WhatsApp Image 2025-12-01 at 10 07 59 PM (1)](https://github.com/user-attachments/assets/acad8c1b-ff07-4378-9f43-b590d81cea80)

#### Interface 3: Summary Screen
• Exercise statistics (Reps, Accuracy %, Average Form Score).
• “Save Session” and “Try Again” buttons.<br/>
![WhatsApp Image 2025-12-01 at 10 08 00 PM](https://github.com/user-attachments/assets/930c9c6f-01ba-4048-ba5e-13d55af81e5e)

#### Model training code
Github - https://github.com/karth8vader/CS663_Project2_training