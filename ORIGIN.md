# Origin

A copy of the gesture recognizer samples (`examples/gesture_recognizer/raspberry_pi` and `examples/gesture_recognizer/python`) from [google-ai-edge/mediapipe-samples](https://github.com/google-ai-edge/mediapipe-samples), commit `46d60d6`.

One change: `recognize.py` uses MediaPipe's current drawing tools, so it runs on MediaPipe 1.x (the original used the removed `mp.solutions`).

Licensed under the Apache License 2.0: see `LICENSE`, copied from mediapipe-samples. Kept as a model of webcam vision in Python. The model file `gesture_recognizer.task` isn't included; the note's `curl` command downloads it.
