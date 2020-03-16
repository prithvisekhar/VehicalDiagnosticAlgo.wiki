# Driver Drowsiness: 

Resources:  [Website](https://www.pyimagesearch.com/2017/05/08/drowsiness-detection-opencv/) 

This feature uses camera in order to capture the eye movement of driver so that I will ensure whether driver is driving with full concentration or fall asleep 

![](https://www.pyimagesearch.com/wp-content/uploads/2017/05/drowsiness_detection_find_face.jpg)
![](https://www.pyimagesearch.com/wp-content/uploads/2017/05/drowsiness_detection_eye_localization.jpg)
![](https://www.pyimagesearch.com/wp-content/uploads/2017/05/drowsiness_detection_eyes_closed.jpg)
![](https://www.pyimagesearch.com/wp-content/uploads/2017/05/drowsiness_detection_alert.jpg)

On the top-left we have an eye that is fully open with the eye facial landmarks plotted. Then on the top-right we have an eye that is closed. The bottom then plots the eye aspect ratio over time. 

As we can see, the eye aspect ratio is constant (indicating the eye is open), then rapidly drops to zero, then increases again, indicating a blink has taken place. 