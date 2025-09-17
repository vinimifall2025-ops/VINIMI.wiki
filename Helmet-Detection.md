# Helmet Detection

In this step, we implemented **detection of helmets** and related safety gear using **YOLOv8** from the Ultralytics library. We loaded specialized weights (`best.pt`) that were fine-tuned for identifying hard hats and related objects in workplace environments, ensuring high accuracy in detecting whether individuals were wearing the required protective gear.

---

## Workflow

1. **Install YOLOv8**  
   - Install or upgrade the YOLOv8 package:
     ```bash
     pip install ultralytics --upgrade
     ```

2. **Load Pretrained Weights**  
   - Download `best.pt` from a trusted source.  
   - These weights were **already trained** on a large construction safety dataset—no additional training was performed in this pipeline.

### Download YOLOv8 Weights

The pretrained weights (`best.pt`) can be downloaded directly using the following command:

```bash
!wget https://huggingface.co/keremberke/yolov8m-hard-hat-detection/resolve/main/best.pt -O best.pt
```

3. **Run Detection on Images**  
   - Images from the dataset were processed through the YOLOv8 model.  
   - The model automatically generated predictions and drew **annotated bounding boxes** around detected helmets and other relevant objects.

4. **Visualization**  
   - Used **OpenCV** and **matplotlib** to visualize detection results.  
   - Provides **immediate, interpretable output** for qualitative assessment.

---

## Tools & Libraries Used

| Component | Purpose |
|-----------|---------|
| **YOLOv8 (Ultralytics)** | State-of-the-art object detection framework used for helmet detection |
| **best.pt** | Pretrained model weights specifically fine-tuned for construction safety gear |
| **OpenCV & Matplotlib** | Visualization of detection results and bounding boxes |

---

## Example Result

The image below shows a **YOLOv8 detection result**, highlighting detected helmets in the scene:

![YOLO Helmet Detection Result](https://raw.githubusercontent.com/vinimifall2025-ops/VINIMI/main/images/yolodetect.jpg)
