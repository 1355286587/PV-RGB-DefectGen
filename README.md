# PV-RGB-DefectGen

PV-RGB-DefectGen is a synthetic photovoltaic RGB appearance defect dataset with pixel-level masks. The dataset is designed for photovoltaic visual inspection and can be used for data augmentation, defect classification, object detection, and semantic segmentation.
The dataset contains four representative photovoltaic appearance defect types:

- Shadow
- Debris
- Dust
- Broken

For each defect category, generated RGB defect images and their corresponding pixel-level masks are provided. This GitHub repository provides a lightweight sample version of the dataset, and the complete dataset is available through Google Drive.

## Dataset Structure

```text
PV-RGB-DefectGen/
├── Images/
│   ├── 1_Shadow/
│   ├── 2_Debris/
│   ├── 3_Dust/
│   └── 4_Broken/
├── Models/
└── README.md

Dataset Description
The Images folder contains generated photovoltaic RGB defect images and corresponding pixel-level masks for four defect categories. In this GitHub repository, each category contains 50 image-mask pairs as a sample subset.
Category	   Description	Number of image-mask pairs in GitHub
Shadow	     Optical attenuation caused by external occlusion	           50
Debris	     Physical occlusion such as bird droppings and fallen leaves	50
Dust	       Continuous surface contamination and optical attenuation	    50
Broken	      Structural damage with local cracks or fractured regions	   50


Complete Dataset Download
Due to the file size limitation of GitHub web upload, the complete dataset is provided through Google Drive.
The complete dataset includes generated images, corresponding pixel-level masks, and the models used in the generation framework.
Download link: Google Drive
Download link:(https://drive.google.com/file/d/1FSjbisk3sGXayvDa8Isea4ampoIWSJx1/view?usp=sharing)
