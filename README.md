# VN-Digitize-AI-engine (Ongoing)

This project is an ongoing Optical Character Recognition (OCR) pipeline for Vietnamese documents. It integrates layout analysis, text detection, and text recognition using deep learning models (ONNX, PyTorch) and custom post-processing.

## Key Features

- Document layout analysis using ONNX models.
- Text detection and recognition for Vietnamese documents.
- End-to-end pipeline: preprocessing, detection, recognition, and result post-processing.
- Modular codebase for easy extension and maintenance.
- Custom utilities for file handling and database integration.

## My Contributions

- Built and integrated the full OCR pipeline (preprocessing, detection, recognition, postprocessing).
- Developed and optimized layout and text recognition modules.
- Implemented ONNX model inference for high performance.
- Designed configuration and utility modules for flexible deployment.
- Created scripts and notebooks for data processing and evaluation.

## Example Output

The pipeline produces both visual and structured outputs:

- **Visual output:** Detected text regions are highlighted and saved as images (see `output/45_tthcm_vietOCR_res_img.jpg`).
- **Unwarped image:** The processed, rectified image is saved as `output/final_unwarped.jpg`.
- **Recognized text:** Results are saved in JSON format, e.g. `output/45_tthcm_res.json`.

Sample visualization:
![Sample OCR Output](output/45_tthcm_vietOCR_res_img.jpg)

## Status

- Ongoing: Actively developing and improving model accuracy and pipeline robustness.

---
For more details, see the code and documentation in each module.
