# Metadata Preparation

In the next step, we prepared the **metadata necessary for mapping each generated image to a specific identity** within our dataset. 

We constructed a CSV file, [`person_metadata.csv`](https://github.com/vinimifall2025-ops/VINIMI/blob/main/people_metadata.csv), containing three crucial fields:

- **Filename** – The name of the image file.  
- **Person’s Name** – The assigned name of the individual in the image.  
- **Mobile Number** – A unique sequential number assigned to each person, starting from a defined base.

For all 450 images, each person was assigned a **sequential mobile number**, and the filenames were generated from the person's name using a **safe formatting routine** to avoid any special character issues.

---

## Purpose

This metadata file ensures that every image in both the **helmet** and **no-helmet** categories is clearly linked to a unique individual. It serves as the backbone for **downstream face recognition and identification tasks**, enabling precise association between image data, identity, and contact details. 

By providing this structure, the dataset supports **robust, person-specific analysis** in subsequent modeling and evaluation phases.

---

## Example

| Filename | Person Name | Mobile Number |
|----------|-------------|---------------|
| ajayshetty.png | Ajay Shetty | 9000000001 |
| gayatriramaswamy.png | Gayatri Ramaswamy | 9000000002 |

> You can download the full CSV file [here](https://github.com/vinimifall2025-ops/VINIMI/blob/main/people_metadata.csv).
