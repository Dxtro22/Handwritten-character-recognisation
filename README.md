# 📝 Devanagari Character Recognition using OpenCV and Keras

This project is a real-time character recognition system that allows a user to draw Devanagari script characters in the air using a green-colored object. The application captures the drawing via a webcam, processes it, and uses a pre-trained Convolutional Neural Network (CNN) to predict the character.

---

## ✨ Features

* **Real-time Video Capture**: Uses OpenCV to capture live feed from the webcam.
* **Gesture-based Drawing**: Tracks a specific color (green by default) to interpret hand movements as drawing strokes.
* **Virtual Blackboard**: Renders the tracked path onto a digital canvas to form a complete character.
* **Deep Learning Prediction**: Employs a pre-trained Keras model (`devanagari_model.h5`) to recognize the drawn character.
* **Interactive UI**: Displays the live camera feed, the detected object, the drawing trail, and the final prediction on the screen.

---

## ⚙️ How It Works

The application's workflow is as follows:

1.  **Camera Initialization**: The script starts the default webcam.
2.  **Color-based Tracking**: In each frame, the script converts the image from BGR to HSV color space to easily isolate a specific color. It creates a mask for a pre-defined range of **green**.
3.  **Contour Detection**: It finds the contours of the green object in the masked frame. The largest contour is assumed to be the user's drawing tool (e.g., a green pen cap or a finger with a green thimble).
4.  **Drawing**: As the green object moves, its center coordinates are stored in a deque. These points are then used to draw lines on both the main video feed (as a temporary trail) and a separate virtual "blackboard" (to form the persistent character).
5.  **Prediction Trigger**: When the user moves the green object out of the camera's view, the system detects that no contours are present. This acts as a trigger to process the drawing.
6.  **Character Recognition**:
    * The complete character drawn on the virtual blackboard is extracted and cropped.
    * This cropped image is resized to 32x32 pixels and pre-processed to match the input requirements of the CNN model.
    * The processed image is passed to the loaded Keras model, which predicts the character class.
7.  **Display and Reset**: The predicted character's name is displayed on the screen. The blackboard and the drawing trail are then cleared, making the application ready to capture the next character.

---

## 🚀 Setup and Usage

Follow these steps to get the application running on your local machine.

### Prerequisites

You must have Python installed. Additionally, you will need the following libraries:

* **OpenCV**: For computer vision tasks.
* **TensorFlow/Keras**: For loading and using the deep learning model.
* **NumPy**: For numerical operations.

### Installation

1.  **Clone the repository** or download the files to a local directory.

2.  **Install the required libraries** using pip:
    ```bash
    pip install opencv-python tensorflow numpy
    ```

3.  **Place the model file**: Ensure that the pre-trained Keras model, `devanagari_model.h5`, is in the same directory as the `application.py` script.

### Running the Application

1.  Navigate to the project directory in your terminal.

2.  Execute the script:
    ```bash
    python application.py
    ```

3.  A window showing your webcam feed will appear.

### How to Draw

1.  Use a **bright green object** as your drawing tool. A pen with a green cap or a small green ball works well.
2.  Bring the green object into the camera's view. You should see a yellow circle tracking it.
3.  Draw a Devanagari character in the air. You will see a red trail following your object.
4.  Once you have finished drawing the character, **move the green object out of the camera's view**.
5.  The application will process the drawing and display the prediction in the bottom-left corner of the window (e.g., `Conv Network : 01_ka`).
6.  To close the application, press the **`Esc`** key.

---

## 📂 File Structure
