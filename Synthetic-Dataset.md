# Synthetic Dataset

To train and evaluate the models, we created a **comprehensive synthetic dataset** representing diverse real-world scenarios.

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
| ![Ajay Shetty – Helmet](images/ajayshetty.png) | ![Gayatri Ramaswamy – No Helmet](images/gayatriramaswamy.png) |

> These images must be located in the **root** of your repository so the links work correctly.

---

## Summary

By generating a photo-realistic dataset of workers with and without helmets, this project provides a **robust foundation** for training and evaluating AI systems that ensure safety compliance in construction and industrial environments.
