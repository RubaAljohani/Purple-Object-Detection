# Purple Object Detection Using OpenCV

## Introduction

in this task i used OpenCV in Google Colab. The purpose of the task was to apply a computer vision technique for color recognation in different images.

 the target color was Purple. The program analyzes each image, identifies the purple areas, and draws a  box around the detected purple objects.

## Task Objective

The objective of this task is to use OpenCV color recognition to identify purple objects while ignoring objects with other colors.

To test the detection process, we used 3 different images:

- An image containing one purple object.
- An image containing several objects with different colors, including purple.
- An image containing no purple objects.

## Tools and Libraries

The task was fufilled using:

- Google Colab
- Python
- OpenCV
- NumPy
- Matplotlib

## Input Images

### Purple Object

The first image contains one purple flower. It was used to test whether the program could detect a clear purple object.

<img src="purple_object.jpg" width="350" alt="Purple flower input image">

### Mixed Objects

The second image contains objects with different colors. Only one of the objects is purple.

This image was used to test if the program could distinguish the purple object from the other colors.

<img src="mixed_objects.jpg" width="350" alt="Mixed colored objects input image">

### No Purple Object

The third image does not contain any purple objects.

It was used to check whether the program would correctly return zero detections when the target color wasn't seen.

<img src="no_purple_object.jpg" width="350" alt="Input image without purple objects">

## Method

The images were first uploaded to Google Colab and read using OpenCV.

OpenCV reads images using the BGR color format. Each image was therefore converted from BGR to HSV because HSV makes it easier to separate colors according to their hue, saturation, and brightness.

A lower and upper HSV range was defined for purple. OpenCV then created a mask in which the purple areas appeared white and the remaining areas appeared black.


A minimum-area condition was applied to prevent very small areas from being counted as objects(multi colored object). Lastly, a box and the label `Purple Object` were added around every detected purple area.

## Results

### Purple Object Detection

The program successfully detected the purple flower in the first image and placed a  box around it.

<img src="result_purple_object.png" width="500" alt="Purple flower detection result">

### Detection Among Mixed Objects

In the mixed-objects image, the program detected the purple object while ignoring the red, yellow, brown, and other non-purple objects.

<img src="result_mixed_objects.png" width="500" alt="Purple detection among mixed objects">

### Image Without Purple Objects

The program did not draw any bounding boxes in the third image because no purple objects were present.

<img src="result_no_purple_object.png" width="500" alt="No purple object detection result">


## Task Files

The repository includes:

- `opencv_purple_object_detection.ipynb`
- `purple_object.jpg`
- `mixed_objects.jpg`
- `no_purple_object.jpg`
- `result_purple_object.png`
- `result_mixed_objects.png`
- `result_no_purple_object.png`

## Conclusion

This task successfully applied OpenCV color recognition to detect purple objects in images. The program identified purple objects in the first two test images and returned zero detections for the image without purple objects.

