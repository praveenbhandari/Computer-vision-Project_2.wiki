# AI Fitness Coach (CV Group 5)

## Group 5, Member Names:
- Navdeep Singh  
- Praveen Bhandari  
- Shreya Kumari  
- Karthikeyan Vijayaraj  

---

# Section 1: Execution Instructions

Instructions for downloading and running the code.  
These steps ensure the submitted Android project runs successfully.

---

## Screenshot 1.1 – Files Uploaded to Project Turn-In Folder
<img width="639" height="345" alt="Screenshot 2025-12-01 at 11 52 28 PM" src="https://github.com/user-attachments/assets/dc36de91-48de-43d6-aa5f-ebf36d41efcc" /><br/>

This screenshot displays the `.zip` file uploaded to the Blackboard **Project 2** turn-in folder.  
The file contains the complete Android project, including:

- `src/` — Kotlin/Java codebase  
- `res/` — layouts, drawable assets, themes  
- `AndroidManifest.xml` — app configuration  
- External libraries (OpenCV, MediaPipe, TFLite, etc.)

---

## Screenshot 1.2 – Directory View of the Unzipped "temp" Directory
<img width="415" height="636" alt="Screenshot 2025-12-01 at 11 54 15 PM" src="https://github.com/user-attachments/assets/f7fdff0a-350f-40b1-9f2a-824c02de4a2e" /><br/>

After extracting the archive, the directory should contain:

- `src/` – Source code  
- `res/` – App UI resources  
- `AndroidManifest.xml`  
- `build.gradle.kts` – Gradle build configuration  
- Additional library files & dependencies  

This confirms that the unzipped folder is a valid Android Studio project root.

---

## Screenshot 1.3 – IDE (Android Studio/Eclipse) After Importing the Project
<img width="625" height="391" alt="Screenshot 2025-12-01 at 11 54 51 PM" src="https://github.com/user-attachments/assets/0a64300a-93da-4e9d-aae4-faf70629d278" /><br/>

Steps to Import the Project:

1. Open Android Studio (or Eclipse with ADT).  
2. Go to **File → Import Project / Existing Android Code**.  
3. Select the extracted directory shown in Screenshot 1.2.  
4. Ensure dependencies (e.g., OpenCV module) are properly recognized.  
5. Allow Gradle to sync and finish building.  
6. Confirm the project loads without errors.

---

## Screenshot 1.4 – Running the Application
<img width="621" height="400" alt="Screenshot 2025-12-01 at 11 55 12 PM" src="https://github.com/user-attachments/assets/a3dc4d82-5258-4c6a-a1e6-4d6be7d9c875" /><br/>

Steps to Run:

1. Right-click the **app** module or click **Run ▶** in Android Studio.  
2. Select **Run as Android Application**.  
3. Choose a physical device or emulator (AVD).  
4. Grant permissions on first launch (Camera, Internet).  
5. The app should display the starting UI / camera feed.

This confirms the application compiles, installs, and launches correctly.

---

# Section 2: Code Description

This section outlines the major components and how they interact inside the **cv_prod_2** Android application.

---

## Core Application Modules

### `app/build.gradle.kts` – Module-Level Gradle Configuration
- Enables Jetpack Compose  
- Declares dependencies: CameraX, TFLite, MediaPipe, Gemini  
- Handles asset bundling (TFLite models, pose task file)

### `AndroidManifest.xml` – Application Manifest
- Requests Camera & Internet permissions  
- Declares app entry points

### `MainActivity.kt` – UI Orchestration
- Manages navigation between Home, Detection, and History screens  
- Loads exercise metadata and ML outputs  
- Binds CameraX + ExerciseClassifier results to UI  
- Integrates Gemini AI for posture feedback

### `ExerciseClassifier.kt` – ML Engine
- Loads MediaPipe Pose Landmarker (33 landmarks)  
- Processes frame-by-frame pose detection  
- Manages TFLite inference  
- Computes:
  - Classification label  
  - Confidence score  
  - Probability  
  - Textual feedback

### `GeminiHelper.kt` – AI Coach Wrapper
- Uses **Gemini 1.5 Flash** for:
  - Posture analysis  
  - Quick posture tips  
  - Workout suggestions  
  - Session summaries  
- Provides robust fallback content if network unavailable  
- Parses structured JSON-like responses for posture scoring

### `ui/` – Reusable Compose UI Components
- Exercise cards  
- Tutorial sections  
- Buttons, chips, sections used by MainActivity

---

## Assets and Supporting Files

### `app/src/main/assets/`
- Contains:
  - `squat_model.tflite`
  - `pose_landmarker_lite.task`  
- Loaded by ExerciseClassifier during runtime

### `proguard-rules.pro`
- Ensures ML and reflection-based library classes are not stripped in release builds

### Gradle Wrapper Files
- `gradlew`, `gradlew.bat`, `gradle/wrapper/**`  
- Ensures consistent build environment

### `requirements_test.txt`
- Includes Python dependencies (not used in Android runtime)

---

# Section 3: Testing

Below are screenshots from the application to demonstrate successful execution and functionality.

---

## Screenshot 3.1a – App Icon and Starting GUI
<img width="290" height="624" alt="Screenshot 2025-12-01 at 11 56 55 PM" src="https://github.com/user-attachments/assets/aed48116-fc78-4760-ad45-4d14275d5dbe" /><br/>
<img width="327" height="686" alt="Screenshot 2025-12-01 at 11 57 27 PM" src="https://github.com/user-attachments/assets/6a5a0733-3b30-4901-9b54-ac432f1688f3" /><br/>

This shows the splash screen and initial UI when launching the application.

---

## Section 3.2 – Using the App Interfaces
<img width="330" height="693" alt="Screenshot 2025-12-01 at 11 58 36 PM" src="https://github.com/user-attachments/assets/6795a230-9934-4d09-8efb-bd7333f6d869" /><br/>
<img width="294" height="652" alt="Screenshot 2025-12-01 at 11 59 04 PM" src="https://github.com/user-attachments/assets/79e3b293-8a54-4690-937c-0ab756f8b970" /><br/>

This section includes:
- Exercise selection  
- How-to-perform screens  
- Tutorials  
- Common mistakes lists  
- Live posture detection screens  

---

## Screenshot 3.2a – Active
<img width="318" height="676" alt="Screenshot 2025-12-01 at 11 59 33 PM" src="https://github.com/user-attachments/assets/ffdfd125-9829-4439-8333-0423fa00e3fd" /><br/>
Image in the Application shows the app detecting the squat posture with:
- Real-time camera feed  
- AI labels  
- Pose skeleton  
- Confidence meter  
- AI coach feedback  

---

## Screenshot 3.2b – Results of the App Running on Live Image(s)
<img width="212" height="466" alt="Screenshot 2025-12-01 at 11 59 58 PM" src="https://github.com/user-attachments/assets/914129b1-823c-4c83-bb17-95fffefefa82" /><br/>

Displays classification results, confidence score, and coaching tips generated during active detection.

---

# Section 4: Comment

The application runs smoothly on both emulator and physical Android devices.  
OpenCV, MediaPipe, and TFLite integrations work correctly.  
No major bugs were encountered during final QA.

Generative AI features (Gemini) work with fallback for offline mode.

---

# Section 5: YouTube URL

Project Demo Video:  
**https://youtube.com/shorts/RsS_lLhTyLg**