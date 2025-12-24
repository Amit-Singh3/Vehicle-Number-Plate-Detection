🚗 Vehicle Registration Number Identification using YOLO
📌 Overview
This project aims to automatically detect and recognize vehicle registration number plates using the YOLO object detection model and OCR-based text extraction.
It identifies the number plate from an image, crops it, preprocesses it, and extracts the registration number in text form.
The system is designed to work on Indian number plates, which have a wide variety of sizes, fonts, colors, and formats—making the problem challenging and realistic.

📌 Key Features
•	🚘 Detects number plates from vehicle images using YOLO
•	✂️ Automatically crops the detected number plate region
•	🖼 Applies preprocessing to improve text clarity
•	🔤 Extracts plate numbers using OCR
•	📸 Works on images with various lighting & angles
•	⚡ Can be extended for real-time video or CCTV feeds


📌 Project Motivation
Indian number plates differ widely—state codes, fonts, backgrounds, sizes—making automated identification difficult. The goal of this project is to build a fast, reliable, and scalable system for applications such as:
•	Toll booths
•	Traffic surveillance
•	Parking systems
•	Automated gates
•	Law enforcement
•	Smart city applications


📌 Dataset
This project uses a publicly available dataset of Indian vehicle number plates from Kaggle. The dataset includes:
•	1600+ images
•	YOLO-format annotations
•	Various lighting & angle conditions
•	Real-world Indian traffic scenarios
([link:](https://www.kaggle.com/datasets/ronakgohil/license-plate-dataset))


📌 Technologies Used
•	YOLO – Number plate detection
•	Python – Core development
•	OpenCV – Image processing & plate preprocessing
•	OCR – Text extraction
•	Tensorflow – YOLO training & inference
•	Numpy / Matplotlib – Utility functions

📌 How the System Works
1. Input Image
User provides an image or a frame from live video.
2. YOLO Detection
YOLO detects the number plate and returns bounding box coordinates.
3. Plate Cropping
Using the coordinates, the number plate is cropped from the image.
4. Preprocessing
Techniques like:
•	Grayscale
•	Noise removal
•	Thresholding
•	Edge sharpening
are applied for clarity.
5. OCR Extraction
Clean image is fed to Tesseract OCR → Produces text output.
6. Output
The detected vehicle number is displayed or stored.
