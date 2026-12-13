# Final project

## Emotion Detection Web Application

An AI-based web application that detects the emotions (anger, disgust, fear, joy, sadness) expressed in a piece of text, using the Watson NLP `EmotionPredict` service, packaged as the `EmotionDetection` Python package and deployed with Flask.

### Project structure

```
EmotionDetection/
    __init__.py
    emotion_detection.py
static/
    mywebscript.js
templates/
    index.html
server.py
test_emotion_detection.py
```

### Running

```bash
python3 -m pip install flask requests
python3 server.py          # app on http://localhost:5000
python3 test_emotion_detection.py
pylint server.py
```
