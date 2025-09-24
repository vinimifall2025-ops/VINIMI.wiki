# Dataset Preparation (Real-world)

## Overview
The Vinimi project aims to build a Vision-Language Model (VLM)-based system for **construction site safety monitoring**.  
A reliable dataset is the foundation for this, and our dataset journey happened in **two stages**:

1. **Synthetic Data (Initial Stage)**  
   - At first, we experimented with **synthetic datasets** (computer-generated PPE and helmet images).  
   - This helped us quickly prototype the pipeline, test model training, and understand feasibility.  

2. **Real-world Data (Current Stage)**  
   - We then created our **own real dataset** using actual helmets, participants, and construction-like settings.  
   - This adds practical diversity and robustness, making the system closer to real deployment.  

---

## Key Aspects of the Real-world Dataset

### 1. Realistic Hardhat Collection
- We used **actual construction hardhats** and captured images in **different lighting conditions** (bright outdoors, dim indoors).  
- This ensures our dataset reflects **real-world challenges** where lighting isn’t always uniform.  

---

### 2. With / Without Helmet
- For each participant, we captured:  
  - **With helmet** examples  
  - **Without helmet** examples  
- This provides a **direct comparison** for the model to learn helmet vs no-helmet cases.  

#### Example Images:
<p align="center">
  <table>
    <tr>
      <td align="center" style="border: 1px solid #ccc; padding: 5px;">
        <b>With Helmet</b><br>
        <img src="https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/gururaj1.jpg?raw=true" 
             width="250"/>
      </td>
      <td align="center" style="border: 1px solid #ccc; padding: 5px;">
        <b>Without Helmet</b><br>
        <img src="https://github.com/vinimifall2025-ops/VINIMI/blob/main/images/sai3.jpg?raw=true" 
             width="250"/>
      </td>
    </tr>
  </table>
</p>

---

### 3. Demographic Variety
- We included **different genders** to reduce bias.  
- This helps the system generalize across **different face shapes and hair patterns**.  

---

### 4. Video Data
- In addition to still images, we recorded **short videos** of participants:  
  - Walking, moving naturally  
  - Sometimes wearing helmets, sometimes not  
- This prepares the model for **real-time monitoring** where people are in motion.  

---

### 5. Naming Convention
- Files are named systematically:  
  - `<name><index>` (e.g., `ravi1`, `ravi2`, `ravi3` …)  
- This keeps track of **who contributed**, supports **variations per person**, and simplifies **dataset management**.  

---

## Summary
The dataset is designed to be **practical and robust**, covering:

- ✅ Synthetic dataset for early testing  
- ✅ Real construction-like backgrounds  
- ✅ Mixed lighting conditions  
- ✅ Balanced samples of helmet and no-helmet cases  
- ✅ Gender diversity  
- ✅ Both images and videos  
- ✅ Systematic file naming  

Together, the **synthetic + real-world data** form the backbone of our pipeline for **face detection** and **helmet monitoring**, making it reliable for downstream **alerting and VLM integration**.  

---
