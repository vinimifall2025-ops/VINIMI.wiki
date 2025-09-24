# Metadata Preparation (Real-world)

For the real-world dataset, we followed the **same metadata preparation technique** as in the synthetic dataset.  
However, since we now have both **images** and **videos**, we created **two separate metadata files**:

1. **Image Metadata (CSV)**  
   - Maps each image to a specific individual.  
   - Contains:  
     - **Filename** – The image file name  
     - **Person’s Name** – Name of the individual  
     - **Mobile Number** – A unique sequential identifier for each person  

2. **Video Metadata (CSV)**  
   - Extends the same structure to video samples.  
   - Contains:  
     - **Filename** – The video file name  
     - **Person’s Name** – Name of the individual  
     - **Mobile Number** – Same unique identifier as in the image metadata  

---

## Purpose

- Ensures that every **image** and **video** is consistently mapped to the correct person.  
- Allows smooth integration for both **face recognition** and **helmet detection** pipelines.  
- Maintains a **unified identity system** across images and videos, enabling downstream alerting and analysis.  

---

## Example (Image Metadata)

| Filename       | Person Name       | Mobile Number |
|----------------|-------------------|---------------|
| ajayshetty1.jpg | Ajay Shetty       | 9000000001    |
| gayatri2.jpg    | Gayatri Ramaswamy | 9000000002    |

---

## Example (Video Metadata)

| Filename       | Person Name       | Mobile Number |
|----------------|-------------------|---------------|
| ajayshetty1.mp4 | Ajay Shetty       | 9000000001    |
| gayatri2.mp4    | Gayatri Ramaswamy | 9000000002    |

---

By structuring metadata this way, both **static images** and **dynamic video frames** are aligned under the same identity mapping, making the dataset **clean, scalable, and consistent**.
