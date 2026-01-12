📁 Project Links & Resources
This document lists all repositories and resources related to the Whole-Slide Nuclei Segmentation using InstanSeg project, along with a brief description of each.
________________


1️⃣ Main GitHub Repository (Code & Documentation)
Link:
👉 https://github.com/kumawat2001/InstanSeg
Description:
This repository contains the complete implementation of a patch-based whole-slide image (WSI) nuclei segmentation pipeline using InstanSeg and OpenSlide.
It includes the main notebook, pipeline logic, and documentation explaining how to run the workflow on any .svs file.
Contents:
* Jupyter/Colab notebook
* README with pipeline explanation and usage
* Configuration files (.gitattributes, .gitignore)
________________


2️⃣ Data Storage – WSI Files (Google Drive)
Link:
👉 https://drive.google.com/drive/folders/1w1X350dHKXcSscJLJ-oA9QIRJ94dSBdq?usp=sharing
Folder Name:
svs
Description:
This Google Drive folder contains whole-slide image files (.svs) used as input to the pipeline.
Users can fetch any WSI from this folder or replace it with their own .svs files by updating the file path in the notebook.
Purpose:
* Store raw WSI data separately from code
* Avoid committing large slide files to GitHub
________________


3️⃣ Google Colab Notebook (Executable Version)
Link:
👉 https://colab.research.google.com/drive/177BCNJ90v8zo5EoIR-c-lVywI3GF0Yqq?usp=sharing
Description:
This is the executable Google Colab version of the main notebook.
It allows users to run the entire pipeline directly in Colab, connect to Google Drive for WSI access, and reproduce results without local setup.
Use Case:
* Quick experimentation
* Running the pipeline without installing dependencies locally
* Easy sharing and reproducibility
