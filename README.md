\# Face Recognition Based Attendance Monitoring System



A Python-based attendance monitoring system that uses face detection and face recognition to automate attendance recording. The application provides a desktop GUI built with Tkinter and uses OpenCV for real-time face detection and recognition.



\## Overview



This project is a practical implementation of computer vision and desktop application development. It allows users to register students, capture facial images, train a face recognition model, and automatically mark attendance when a registered face is recognized through the webcam.



\## Features



\- User-friendly desktop GUI using Tkinter

\- Student registration with ID and name

\- Face image capture through webcam

\- Face detection using Haar Cascade

\- Face recognition using LBPH Face Recognizer

\- Automatic attendance marking

\- Attendance records with date and time

\- CSV-based attendance management

\- Password protection for administrative operations

\- Live attendance display through the GUI

\- Automatic creation of attendance records



\## Technologies Used



| Technology | Purpose |

|---|---|

| Python | Core programming language |

| Tkinter | Desktop GUI |

| OpenCV | Face detection and recognition |

| LBPH Face Recognizer | Face recognition |

| NumPy | Numerical operations |

| Pandas | Data processing |

| Pillow | Image processing |

| CSV | Attendance and student data storage |

| Haar Cascade | Face detection |



\## How It Works



The system follows these main steps:



1\. Register a student by entering their ID and name.

2\. Capture facial images using the webcam.

3\. Detect the face using the Haar Cascade classifier.

4\. Store the captured training images locally.

5\. Train the LBPH face recognition model.

6\. Start the attendance recognition process.

7\. Detect faces from the webcam feed.

8\. Compare detected faces with the trained model.

9\. Identify the registered student.

10\. Record the student's ID, name, date, and time in the attendance file.



\## Installation



\### 1. Clone the repository



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

cd Face-Recognition-Attendance-System

