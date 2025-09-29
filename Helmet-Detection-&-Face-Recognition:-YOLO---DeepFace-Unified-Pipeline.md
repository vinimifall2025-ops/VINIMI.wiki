## Overview
This stage combines **object detection (YOLO)** and **face recognition (DeepFace)** for a **complete construction site safety monitoring system**.  
The goal: identify **who is present** and whether they are **wearing a helmet**, enabling real-time, person-specific alerts.

---

## Step 1: Load Pretrained YOLO Model
- Use a **pretrained YOLOv8 model** specifically trained for hardhat detection.  
- This model can **directly detect helmets** in both images and video frames with high confidence.  

---

## Step 2: Helmet Detection in Images
- Run YOLO inference on the image.  
- Loop through all predicted boxes and select the **most confident helmet detection**.  
- Annotate detection:  
  - **Green box:** helmet detected   

---

## Step 3: Face Recognition on the Same Image
- Detect faces using **OpenCV Haar Cascade**.  
- Extract face embeddings using **DeepFace (VGG-Face)**.  
- Compare embeddings with the **gallery database** to identify the person.  
- Overlay the detection:  
  - Helmet/hardhat box  
  - Person name + phone number  

---

## Step 4: Helmet Detection & Face Recognition in Videos
- **Frame Sampling for Efficiency:**  
  - Sample **N key frames** (e.g., N=6) evenly across each video.  
- **Frame-wise Processing:**  
  - For each frame:  
    - Detect helmets with YOLO, select the **most confident box**  
    - Detect and embed faces, compare with gallery  
    - Record helmet status and recognized person  
- **Majority Voting Technique:**  
  - Each frame gives an independent embedding and recognition result  
  - Use **majority voting** across frames to decide the **final identity** of the person in the video  
  - The frame with the **highest helmet detection confidence** is selected as the representative frame  

---

## Step 5: Combined Safety Monitoring
- After frame-wise processing and majority voting, the system reports for each **image/video**:  
  - **Helmet status:** detected or not  
  - **Person identity:** name + phone  
- Can trigger alerts for non-compliance, linking **helmet-off events** to specific individuals.  

---

## Why This Technique Works
- **YOLO:** fast and accurate helmet/hardhat detection.  
- **DeepFace:** precise identification, linking embeddings to real humans.  
- **Frame-wise embedding + majority voting:**  
  - Reduces errors due to occlusion, movement, or lighting changes  
  - Ensures robust recognition in both images and videos  
- **Best frame selection:** highlights the most confident helmet detection for visualization and reporting.  

---

## Summary
- Integrated **YOLOv8 for helmet detection** and **DeepFace for face recognition**.  
- Processed both **images and videos**, sampling frames for efficiency.  
- Applied **frame-wise embeddings + majority voting** for robust video recognition.  
- Marked detection boxes and labeled recognized persons.  
- Enabled **automated alerts** tied to individual compliance.  
- Provides a **scalable, visual, and AI-powered safety monitoring system**.

---

**Example Images:**  

**Helmet Detection (Image):**  
![Helmet Detection](https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/test_helmet_guru.png)  

**Helmet Detection (Video Frame):**  
![Video Helmet Detection](https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/test_helmet_video_rajinikanth.png)

**Helmet Detection for multiple videos(Video Frame):**  
![Video Helmet Detection](https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/4_video_object_detection.png)
