# PV-RGB-DefectGen

PV-RGB-DefectGen is a synthetic photovoltaic RGB appearance defect dataset with pixel-level masks. The dataset is designed for photovoltaic visual inspection and can be used for data augmentation, defect classification, object detection, and semantic segmentation.

The dataset contains four representative photovoltaic appearance defect types:

- Shadow
- Debris
- Dust
- Broken

For each defect category, generated RGB defect images and their corresponding pixel-level masks are provided. The repository also includes the models used in the generation process.

## Dataset Structure

```text
PV-RGB-DefectGen/
├── Images/
│   ├── 1_Shadow/
│   ├── 2_Debris/
│   ├── 3_Dust/
│   └── 4_Broken/
└── Models/

Dataset Description
The Images folder contains generated photovoltaic RGB defect images and corresponding masks for four defect categories. Each category contains 500 generated defect images and their corresponding pixel-level masks.
Category	Description	Number of image-mask pairs
Shadow	Optical attenuation caused by external occlusion	500
Debris	Physical occlusion such as bird droppings and fallen leaves	500
Dust	Continuous surface contamination and optical attenuation	500
Broken	Structural damage with local cracks or fractured regions	500
The Models folder contains the network models used in the generation framework.

Applications
This dataset can be used for:
Photovoltaic RGB defect image generation research
Data augmentation for photovoltaic defect recognition
Defect classification
Object detection
Semantic segmentation
Evaluation of synthetic-to-real transfer ability

Notes
The generated samples are intended for academic research on photovoltaic visual inspection. The defect categories are defined as shadow, debris, dust, and broken. Each generated image is associated with a corresponding pixel-level mask, which can be used as supervision information for segmentation and detection tasks.
