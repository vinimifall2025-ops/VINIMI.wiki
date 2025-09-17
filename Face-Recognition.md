# Face Recognition

In this step, we implemented **automated face recognition** using deep learning embeddings to uniquely identify individuals in our dataset. 

We processed all generated images in the **helmet** and **no_helmet** folders using the **DeepFace** library, which leverages the pre-trained **VGG-Face** model. For each image, a robust **feature embedding**—a high-dimensional numeric representation of facial characteristics—was extracted and stored alongside the corresponding filename. This allows rapid and efficient comparison during recognition.

> *Each face is represented as a 4096-dimensional vector (embedding) generated using VGG-Face, which is used for similarity comparisons during recognition.*  

---

## Recognition Process

1. **Load Embeddings & Metadata**  
   - All embeddings were loaded into memory.  
   - Each embedding was mapped to the relevant **identity** and **mobile number** using the metadata CSV.

2. **Test Image Recognition**  
   - Compute the embedding for a new/test image.  
   - Compare it to all stored embeddings using **cosine similarity**.  
   - The stored embedding with the **highest similarity** is selected as the recognized person.  

3. **Visualization**  
   - Detected faces in the test image were visualized using **OpenCV** and **matplotlib**, with bounding boxes drawn around the identified faces.

> **Note:** Recognition performance may degrade if the test image differs significantly in background, lighting, pose, or is occluded (e.g., by a helmet or other objects).

---

## Tools & Libraries Used

| Component | Purpose |
|-----------|---------|
| **DeepFace** | High-level Python library for face recognition, wraps several state-of-the-art models |
| **VGG-Face** | Pre-trained deep neural network used to extract facial embeddings |
| **Cosine Similarity** | Compares test face embedding with all dataset embeddings to find the best match |
| **Pandas & NumPy** | Data manipulation, storage of embeddings, and fast mathematical operations |
| **OpenCV & Matplotlib** | Image loading, face detection, and visualization (bounding boxes around faces) |

---

## Example Result

The image below shows a **face recognition result** with the detected face highlighted:

![Face Recognition Result](https://raw.githubusercontent.com/vinimifall2025-ops/VINIMI/main/images/facerecog.jpg)

---

## Downloadable Resources

- [person_metadata.csv](https://github.com/vinimifall2025-ops/VINIMI/blob/main/people_metadata.csv) – Metadata linking images to identities and mobile numbers.  
- [face_embeddings.csv](https://github.com/vinimifall2025-ops/VINIMI/blob/main/face_embeddings.csv) – Precomputed face embeddings for all dataset images.
