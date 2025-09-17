# Synthetic Dataset

In this project, we systematically generated a **comprehensive synthetic dataset** to simulate diverse real-world scenarios for helmet detection and facial recognition in workplace environments. Leveraging the **Stable Diffusion model (Realistic Vision V5.1)**, we created a total of **450 photo-realistic images**—225 featuring Indian individuals wearing safety helmets and 225 without any head protection. 

Each person in the dataset was assigned **unique metadata**, including realistic names, a randomized gender and age group, and varied appearance traits such as beard, spectacles, and skin tone. To ensure coverage of workplace diversity, we incorporated more than **50 distinct construction and industrial scenes**—ranging from construction sites and warehouses to roadwork and factory floors—while also utilizing a mix of helmet colors for added variability. 

The images were systematically organized into **helmet** and **no_helmet** directories for clear separation. By generating this carefully crafted dataset, we provided a **robust foundation** for downstream tasks, enabling high-quality training and evaluation of safety compliance AI systems in construction and industrial contexts.

---

## Dataset Specifications

| Aspect              | Details                                                                                       |
|---------------------|-----------------------------------------------------------------------------------------------|
| **Model Used**      | Stable Diffusion – Realistic Vision V5.1                                                      |
| **Total Images**    | 450 (225 with helmet, 225 without)                                                            |
| **Metadata**        | Each image includes unique metadata: Indian names, gender, age, appearance traits (beard, glasses, skin tone) |
| **Scene Diversity** | 50+ construction & industrial scenes (construction sites, warehouses, roadwork, factories) with multiple helmet colors |
| **Directory Structure** | `helmet/` and `no_helmet/` folders for clear separation |

---

## Example Images

| With Helmet | Without Helmet |
|-------------|----------------|
| ![Ajay Shetty – Helmet](https://raw.githubusercontent.com/vinimifall2025-ops/VINIMI/refs/heads/main/images/ajayshetty.png) | ![Gayatri Ramaswamy – No Helmet](https://raw.githubusercontent.com/vinimifall2025-ops/VINIMI/refs/heads/main/images/gayatriramaswamy.png) |

---

## Summary

By generating a **photo-realistic dataset** of workers with and without helmets, this project provides a **robust foundation** for training and evaluating AI systems that ensure safety compliance in construction and industrial environments.
