# Interview Proctoring Dashboard

Hey there!  
This project is a real-time interview proctoring system built with React. It uses **TensorFlow.js** to detect faces, head movement, and phones. It records video, monitors activity, and gives a **proctoring score out of 100** at the end. Perfect for online interviews or remote assessments.

---

## Features

- Real-time **face detection** with head direction (forward, left, right, tilting).  
- **Phone detection** using object detection.  
- Automatically **aborts the interview** if:  
  - No face is detected for more than 10 seconds  
  - Multiple faces are detected  
- **Activity logs** in real-time.  
- **Video recording** and download.  
- **Proctoring report** with penalties and score out of 100.  
- Lightweight, **frontend-only**, no backend required.

- Usage

On the dashboard, click “Start Interview”.

Allow camera and microphone access when prompted.

Sit in front of your camera. The system will:

Detect your face and head movements in real-time

Detect any phones in your hand

Track activity logs live

Click “Stop Interview” when you’re done.

Watch the recorded video and download it if needed.

Check the proctoring report and see your score out of 100.
