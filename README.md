# PV-RGB-DefectGen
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
