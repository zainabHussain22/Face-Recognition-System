# Face-Recognition-System

A face recognition project built in **Google Colab** using the **face_recognition** library and **OpenCV**. The system detects all faces in a reference photo and compares them with faces in a test photo to identify matching individuals.

## How It Works

1. **Reference Photo**
   - Upload a reference image (`StartPhoto.jpg`) containing one or more faces.
   - The system detects every face and generates a unique face encoding for each person.

2. **Test Photo**
   - Upload a test image (for example, `Test1.jpg` or `Test4.jpg`).
   - The system detects all faces in the test image.

3. **Face Comparison**
   - Each detected face in the test image is compared with the faces from the reference image using face encodings and distance measurements.

4. **Output**
   - The reference image and test image are displayed side by side.
   - Matching faces are highlighted with green bounding boxes and labeled (e.g., **Person_1**).
   - Faces that do not match any reference face are labeled **Unknown**.

## Tech Stack

- Python
- face_recognition
- OpenCV
- NumPy
- Matplotlib
- Google Colab

## Project Structure

```text
Face-Recognition-System/
│── FaceRecognition.ipynb
│── StartPhoto.jpg
│── Test1.jpg
│── Test2.jpg
│── Test3 (not in the pic).jpg
└── Test4.jpg
```

## Running the Project

1. Open `FaceRecognition.ipynb` in Google Colab.
2. Make sure all image files are uploaded to the Colab workspace.
3. Run all notebook cells.
4. Change the `TestPhoto` variable to test different images.
