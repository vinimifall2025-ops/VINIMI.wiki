# Face Recognition in Videos: Pipeline & Majority Voting

## Overview
Video analytics is a **key part of our construction site safety monitoring system**.  
The goal: **identify who is in a video**, using our pre-built gallery of face embeddings from images.

We handle challenges like changing lighting, movement, and occlusions by using a **majority voting approach** across sampled frames.

---

## Step 1: Load Video & Metadata
- Load the video metadata CSV (`videos_metadata.csv`) mapping filenames to person names and phone numbers.  
- Collect all video files from the dataset folder (mp4, avi, etc.).  

---

## Step 2: Frame Sampling for Efficiency
- Processing every frame is **too slow**.  
- Sample **N key frames per video** (e.g., N=6), spaced evenly throughout the video.  
- This ensures the system sees faces at different points in the footage without redundancy.  

---

## Step 3: Face Detection & Recognition (Per Frame)
For each sampled frame:

1. Detect faces using OpenCV Haar Cascade (grab the first detected face).  
2. Crop the face and prepare it for embedding extraction.  
3. Generate the face embedding using DeepFace (VGG-Face model).  
4. Compare with the gallery embeddings using cosine similarity.  
5. Lookup identity using metadata.  
6. If no face is found or recognition fails, mark as **Unknown**.  

Results from all frames are collected for **majority voting**.  

---

## Step 4: Majority Voting — Final Identity Decision
- Frame-wise recognition can vary due to:  
  - Movement, partial occlusion, lighting changes  
- Solution: **majority voting**  
  - Count how many times each identity appears across the sampled frames.  
  - The most frequent name is selected as the **final recognized identity**.  
- Example Outcome:  
  - Video: `gururaj2.mp4`  
  - Frame-wise recognition: `['rajinikanth', 'gururaj', 'gururaj', 'gururaj', 'gururaj']`  
  - Final Recognition: `gururaj` (appeared in 4/6 frames)  

---

## Step 5: Visualization & Best Match Frame
- Optionally display the **frame with the highest confidence match**.  
- Draw bounding box around detected face and label it with the recognized name.  
- Helps in **presentations and validation**, showing practical results visually.  

---

## Why Majority Voting?
- Single-frame recognition is prone to errors.  
- Majority voting acts like a **quick poll across frames** to decide the most likely identity.  
- Makes the system **robust and reliable** for real-world monitoring.  

---

## Purpose
- Track and identify people across videos, not just images.  
- Ensure the automated pipeline works for **real construction site monitoring**.  
- Strong error correction built in for practical deployment.  

---

## Summary
1. Sample frames from each video.  
2. Detect and embed faces per frame.  
3. Compare with gallery embeddings to identify person.  
4. Apply **majority voting** to finalize identity.  
5. Optionally visualize best-match frames for demonstration.  

**Outcome:**  
A practical, robust system for **video-based face recognition**, ready for **live alerting and safety compliance**.

---

**Example Frame:**  
![Test Video Frame](https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/test_face_video_guru.png)
