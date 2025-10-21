-----

# 🛠️ Welding Groove Keypoint Detection & Analysis

This project utilizes the **YOLOv8-Pose** model from the **Ultralytics** framework to perform keypoint detection on images and videos of welding grooves (specifically V-groove and U-groove). The keypoint coordinates are then used to calculate crucial geometric metrics such as **Depth** and **Cross-sectional Area**, and estimate the required **Filler Metal Volume**. The entire pipeline is designed to run in a Google Colab environment and is wrapped in a **Gradio** interface for easy interaction.

## ✨ Features

  * **Keypoint Detection:** Uses a pre-trained or custom-trained YOLOv8-Pose model to locate specific keypoints defining the welding groove geometry.
  * **Geometric Analysis:** Calculates groove Depth, Cross-sectional Area (Area per unit length), and start/end points in both pixels and millimeters.
  * **Filler Metal Volume Estimation:** Calculates the estimated required filler metal volume based on the cross-sectional area and a user-defined weld length.
  * **Image & Video Processing:** Supports analysis for both static images and video sequences.
  * **Interactive Interface:** A Gradio interface provides a user-friendly way to upload media and view results.
  * **Google Drive Integration:** Seamlessly handles model weights and dataset paths from Google Drive.

## ⚙️ Setup and Prerequisites

This script is designed to run in a **Google Colab** environment.

### 1\. Google Drive Structure

The script expects a specific folder structure in your Google Drive:

```
MyDrive/
└── welding_keypoint_dataset/
    ├── data.yaml                 # YOLO dataset configuration file
    ├── train/
    │   └── images/
    └── valid/
        └── images/
└── welding_keypoint_runs/        # Directory for trained models and logs
    └── v_u_groove_pose_model/    # Project name
        └── weights/
            └── best.pt           # Trained model (will be created on first run)
```

**Note:** Ensure your `data.yaml` correctly points to the `train` and `valid` image/label directories and defines the keypoint structure and class names (`V-groove`, `U-groove`).

### 2\. Dependencies

The script automatically handles the installation of required libraries.

```python
!pip install ultralytics
!pip install -q ultralytics # for Gradio deployment
```

Other core libraries used: `os`, `cv2`, `pandas`, `numpy`, `tempfile`, `gradio`, `matplotlib`, `warnings`, `logging`.

## 🚀 Usage Guide

### 1\. Run the Colab Notebook

Execute all cells in the provided Google Colab script sequentially.

The script performs the following steps:

1.  **Mount Google Drive:** Connects to your Google Drive (`/content/drive`).
2.  **Install Dependencies:** Installs `ultralytics` and other necessary libraries.
3.  **Path Verification:** Checks for the existence of the dataset files and directories.
4.  **Model Training (Conditional):**
      * If the trained model (`best.pt`) exists at the specified `model_path`, it **skips** training and loads the existing model.
      * If the model does **not** exist, it starts training a new YOLOv8-Pose model using the `yolov8n-pose.pt` base model.
5.  **Model Loading:** Loads the trained or pre-existing model for inference.
6.  **Launch Gradio Interface:** Starts the interactive web interface, providing a public URL for access.

### 2\. Gradio Interface

Once the script completes, click the public URL provided by `demo.launch(share=True, debug=True)` to access the interface.

#### Tab: Image Inference

1.  **Upload Image:** Upload a static image containing a welding groove.
2.  **Weld Length (mm):** Input the actual length of the weld seam in millimeters (e.g., `100`). This is used for volume calculation.
3.  **Run Inference:** Click the button to process the image.
4.  **Outputs:**
      * **Processed Image:** The input image with keypoints and bounding boxes.
      * **Welding Path Plot:** A plot visualizing the detected keypoints as the groove profile.
      * **Analysis Results:** Textbox showing the Groove Type, Depth, Area (Volume/Length), and Start/End points in millimeters and pixels.
      * **Required Filler Metal Volume:** The calculated volume in $mm^3$.
      * **Keypoint Coordinates:** A dataframe listing the coordinates of each detected keypoint (P1, P2, etc.) in pixels and millimeters.

#### Tab: Video Inference

1.  **Upload Video:** Upload a video file containing the welding process or groove images.
2.  **Run Inference:** Click the button to process the video.
3.  **Outputs:**
      * **Processed Video:** The video with keypoints and bounding boxes overlaid on each frame.
      * **Cumulative Welding Path Plot:** A single plot showing the path of all detected keypoints across all frames.
      * **Analysis Results (Per Frame):** A textbox containing the metrics (Depth, Area, etc.) for each analyzed frame.
      * **Keypoint Coordinates (All Frames):** A dataframe listing all keypoints from all frames.

## 💻 Key Functions

| Function | Description |
| :--- | :--- |
| `mm_from_pixels(px)` | Converts a pixel value to millimeters using a `PIXEL_TO_MM` constant (default $0.1$). |
| `calculate_groove_metrics(points)` | Uses the keypoint coordinates to calculate **Depth** and **Area** (using the Shoelace formula) of the groove. |
| `analyze_keypoints(results, frame_idx)` | Extracts keypoint coordinates from the YOLO results and formats them into a list of dictionaries with pixel and millimeter values. |
| `plot_welding_path(points, title)` | Generates a Matplotlib plot of the keypoints, visualizing the groove profile. |
| `process_image(image, weld_length_mm)` | Main function for image analysis, calls helper functions and calculates **Filler Metal Volume**. |
| `process_video(video)` | Main function for video analysis, processes frame-by-frame and saves an annotated video file. |

-----

