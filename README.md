### Hi, I'm Lokesh Jain 👋

**Assistant Professor (CSE), REVA University, Bengaluru** · **M.Tech Researcher, ABV-IIITM Gwalior**  
Researching **Medical Image Analysis**, **Weakly Supervised Instance Segmentation**, **Zero-Shot Cross-Domain Generalization**, and **Label-Efficient Point-of-Care Diagnostics**.

[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--0487--459X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0003-0487-459X)
[![Email](https://img.shields.io/badge/Email-jlokesh2203%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:jlokesh2203@gmail.com)

---

### 🔬 Featured Research

1. **[EAU-Net: Edge-Aware Attention U-Net for Blood Cell Segmentation and Counting](https://github.com/jlokesh22/EAU-Net-Blood-Segmentation)** *(Submitted to IEEE Journal of Biomedical and Health Informatics, Manuscript ID: JBHI-06620-2026 — Under Review)*
   - Diagnoses **NMS-induced erythrocyte undercounting** in high-mAP object detectors and resolves it via multi-scale **AWARE** context encoding, **Spatial Attention Gates**, parallel boundary supervision, and **Distance-Transform Watershed** counting.
   - Achieves **`82.47%` mIoU**, **`88.39%` mDice**, and **`0.9376` RBC Count MAE** (`4.7×` reduction over YOLOv8 at `98.68% mAP@0.5`), plus zero-shot domain transfer to **BCCD**, **SegPC-2021** (`78.12%` Dice), and **ErythrocytesIDB** (`57.06%` Dice).

2. **[HemaQuery-Net: Physics-Informed Query-Guided Instance Segmentation & Counting](https://github.com/jlokesh22/HemaQuery-Net)** *(Manuscript in Preparation targeting IEEE TMI/MedIA; Code Release Planned Upon Submission)*
   - Weakly supervised `32.0M`-param framework combining a **ConvNeXt-Tiny + Beer–Lambert Stain-OD & 4-orientation Gabor Stem**, an `O(HW)` **AWARE-PAN** axial state-mixing neck, center-guided masked queries, and **Soft-SCRI** SAM 2.1 distillation.
   - Reaches **`0.7143` RBC MAE / `0.7302` Total MAE** (`0.9677 mAP50`, `0.9511 CCC` single-scale `v1`; `0.7857 ± 0.0550` 3-seed Total MAE) at **`17.32 FPS`** on Tesla T4 and generalizes zero-shot across **BCCD**, **ErythrocytesIDB2/3**, **Chula-RBC-12**, and **SegPC-2021**.

---

### 🛠️ Core Technical Stack
- **Deep Learning & Vision:** PyTorch, torchvision, Albumentations, OpenCV, SAM / SAM 2.1, ConvNeXt, YOLOv8 / YOLO11, Mask R-CNN, Mask2Former
- **Clinical & Scientific Domains:** Brightfield Hematology / Whole-Smear Microscopy, Weakly Supervised Segmentation, Domain Shift & Stain Normalization, Point-of-Care Diagnostics
