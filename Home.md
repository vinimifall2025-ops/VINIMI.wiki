# **Welcome to the VINIMI wiki!**

## **Project Overview**

This project focuses on automating safety compliance checks in construction and industrial environments.
It combines computer vision and vision-language models to identify people, verify helmet usage, answer questions, and send alerts.

**key components:**

•	**Image Upload & QA**: User uploads a construction site photo and asks questions about people in the photo (e.g., "What is this guy’s name?" or "Is he wearing a helmet?").

•	**Person Identification**: Detect and identify individuals (by name).

•	**PPE Detection**: Detect if the person is wearing a helmet (PPE compliance).

•	**Notification System**: Send a warning message to the person (SMS alert) if safety violation found.


## **System Modules**

| Module               | Goal                                          | Tools to Explore                          |
|----------------------|-----------------------------------------------|-------------------------------------------|
| **Identity Detection** | Detect and identify people in the image        | `face_recognition` (Python), DeepFace     |
| **Safety Gear Detection** | Check if a helmet is present                | YOLOv8 or other object detection models   |
| **Vision-Language Q&A** | Interpret user questions and map them to image queries | Pretrained VLMs (e.g., LLaVA, BLIP-2) |
| **Alerting Service**   | Send SMS                    | Twilio / Firebase                          |
| **UI / Application**   | Allow users to upload images and ask questions | Streamlit / Gradio                        |

