# Face-Recognition-System
A  face recognition project built in Google Colab using the face_recognition library and OpenCV. It detects all faces in a reference photo, then checks a separate test photo to see if any of those same people appear in it.

How It Works


Reference photo — upload a photo containing one or more faces (e.g. StartPhoto.jpg). The system detects every face in it and generates a unique numeric "fingerprint" (encoding) for each one.
Test photo — upload a second photo (e.g. Test1.jpg). The system detects faces in this photo too.
Comparison — each face found in the test photo is compared against every known fingerprint from the reference photo, using face distance and matching thresholds.
Output — the reference photo and test photo are displayed side by side, each with green boxes around matched faces and a label (e.g. Person_1) showing which known face they correspond to. Unmatched faces in the test photo are labeled Unknown.


Tech Stack :
Python,
face_recognition ,
OpenCV ,
NumPy,
Matplotlib ,
Google Colab .

Face-Recognition-System/
│
├── FaceRecognition.ipynb
├── StartPhoto.jpg
├── Test1.jpg
├── Test2.jpg
├── Test3 (not in the pic).jpg
└── Test4.jpg
