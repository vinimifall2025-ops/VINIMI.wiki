# Face Embedding & Recognition Pipeline

## Overview
The face recognition pipeline connects our dataset of **helmet/no-helmet images** to **real people** through embeddings, metadata, and recognition logic.  
This ensures our construction site monitoring system isn’t just detecting faces—it can **identify individuals**, link them to their details, and support **safety alerts**.

---

## Step 1: Extract Face Embeddings 

**Goal:**  
Transform every face image into a **numerical vector (embedding)** that the system can compare mathematically.

**Process:**  
- Used **DeepFace** (built on models like VGG-Face).  
- Processed each image in the dataset folder.  
- Extracted embeddings even when faces weren’t perfectly detected (helpful in construction scenarios).  
- Stored embeddings and corresponding filenames in a structured format.  

**Output:**  
- A DataFrame containing:  
  - Image filename  
  - Embedding vector  
- Quick validation by printing head samples and total embeddings created.  

---

## Step 2: Prepare for Person Lookup (Mapping Names & Phones)

**Goal:**  
Make embeddings meaningful by linking them to **real individuals**.  

**Process:**  
- Loaded metadata CSV files (images + videos).  
- Mapped filenames → Person Name + Phone Number.  
- Used filename prefixes (e.g., `ravi1`, `ravi2`) to build a dictionary for easy lookup.  

---

## Step 3: Load/Process Embedding Gallery for Matching

**Goal:**  
Get the embedding gallery ready for **face matching**.  

**Process:**  
- Loaded saved embeddings from CSV.  
- Converted stored strings back to numpy arrays.  
- Kept filenames aligned for accurate mapping.  

---

## Step 4: Person ImageID → Metadata Mapping

**Goal:**  
Enable instant lookup of **who a face belongs to**.  

**Process:**  
- Built an `imageid_to_info` dictionary.  
- Each image ID (filename without extension) maps directly to the person’s **name and phone number**.  

---

## Step 5: Test Recognition (Face Matching & Annotation)

**Goal:**  
Check if the system correctly identifies faces from test images.  

**Process:**  
1. Extract test embedding using the same method as gallery creation.  
2. Compare test embedding with all gallery embeddings using **cosine similarity**.  
3. Pick the **highest similarity** as the best match.  
4. Retrieve corresponding metadata (name, phone).  
5. Detect the face in the test image with OpenCV Haar Cascade.  
6. Draw bounding boxes + annotate with name and phone.  
7. Visualize result with matplotlib.  

**Test Image Example:**  
![Test Image](https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/test_face_sai.png)

---

## Why This Matters

- Enables **real-time monitoring** in construction sites.  
- Alerts (like **helmet-off**) are tied to **actual individuals**.  
- Supports **batch image/video processing** for gallery creation.  
- Produces **annotated results** for demos, reports, and presentations.  

---

## Bottom Line
We’re not only crunching numbers—our system maps faces back to **real humans** with their details.  
This allows targeted safety alerts, reliable monitoring, and meaningful reporting in **practical construction environments**.
