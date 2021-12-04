OpenCV image processing and computer vision projects.

## Python
Ensure that python has installed the proper packages for openCV. It is recommended to build openCV in a virtual environment with these [instructions](https://www.pyimagesearch.com/2018/08/17/install-opencv-4-on-macos/) (or find instructions for your computers operating system). One can also enter `pip install opencv-contrib-python` and may not run into any issues. More information can be found [here](https://www.pyimagesearch.com/2018/09/19/pip-install-opencv/).

### ArUco-Claw
Code for actuating robot claw based on Aruco marker IDs and distances for the 2019 UofA open house.

1. Generate markers or use the ones in `\markers`
2. Capture calibration images and calibrate
3. Use either `trackAruco` for straight image processing or `blockManipulator` to coordinate with a gripper over serial (need Arduino with `main.ino` sketch)

### ArUco Raw
Code for calibrating a camera based on ArUco markers. 

### Camera Threading
Camera class that runs image capture on a separate thread to allow for optimal frame rates. 

### Stream
Very basic script for getting a webcam stream and displaying it in a window. Press `q` to end the program.

### HSV Slider
Filters webcam image in HSV color range so that a threshold value can be found for a mask or filter. Adjust the sliders and record values for later use. Press `q` to end the program.

## C++
Future development.
