# Women-Safety-Analytics-using-Person-Detection-and-Gender-Classification
Of course\! Here is a comprehensive README file for your GitHub repository.

-----

# Women Safety Analytics using Person Detection and Gender Classification 🛡️

This project is a computer vision-based application designed to enhance women's safety by analyzing images or video frames to detect people and classify their gender. By providing demographic insights (male/female ratios) in specific areas, this tool can help identify potentially unsafe environments and inform security measures.

The application is built using a two-stage pipeline:

1.  **Person Detection**: A custom-trained **YOLOv8** model detects all individuals in an image.
2.  **Gender Classification**: A **ResNet50** model, fine-tuned using transfer learning, classifies the gender of each detected person.

The project is wrapped in a user-friendly web interface created with **Streamlit**.

## ✨ Features

  - **Accurate Person Detection**: Utilizes the state-of-the-art YOLOv8 model to locate people in images.
  - **Gender Classification**: Classifies detected individuals as 'Male' or 'Female' with high accuracy.
  - **Visual Feedback**: Overlays bounding boxes and gender labels on the original image for clear visualization.
  - **Interactive Web UI**: A simple and intuitive web application built with Streamlit for easy image uploads and analysis.

-----

## ⚙️ Project Workflow

The application follows a sequential pipeline to process an input image and deliver the final annotated output.

1.  **Image Upload**: The user uploads an image through the Streamlit web interface.
2.  **Person Detection**: The image is fed into the fine-tuned **YOLOv8 model**. The model returns the bounding box coordinates for every person detected.
3.  **Cropping & Preprocessing**: For each detected person, the corresponding region (defined by the bounding box) is cropped from the main image. This cropped image is then resized and preprocessed to match the input requirements of the gender classification model.
4.  **Gender Classification**: The preprocessed image of the person is passed to the **ResNet50 model**, which predicts the gender.
5.  **Annotation & Display**: The original image is annotated with bounding boxes around each person and their predicted gender label. The final processed image is displayed to the user.

-----

## 🛠️ Technology Stack

  - **Backend**: Python
  - **Deep Learning Frameworks**: TensorFlow, Keras, PyTorch
  - **Person Detection**: Ultralytics YOLOv8
  - **Gender Classification**: ResNet50 (Transfer Learning)
  - **Web Framework**: Streamlit
  - **Core Libraries**: OpenCV, Pillow, NumPy, Matplotlib

-----

## 📂 Datasets

The models were trained on the following public datasets:

1.  **Person Detection Model**:

      - **Dataset**: Person Detection Dataset from Roboflow
      - **Details**: This dataset was used to fine-tune the YOLOv8n model to improve its accuracy in detecting people in various scenarios.

2.  **Gender Classification Model**:

      - **Dataset**: CCTV Gender Classifier Dataset from Kaggle
      - **Details**: This dataset, containing images of males and females from CCTV footage, was used to train the head of a pre-trained ResNet50 model.

-----

## 🚀 Setup and Installation

To run this project locally, follow these steps:

**1. Clone the Repository**

```bash
git clone https://github.com/your-username/women-safety-analytics.git
cd women-safety-analytics
```

**2. Create a Virtual Environment (Recommended)**

```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate
```

**3. Install Dependencies**
Create a `requirements.txt` file with the following content:

```
tensorflow
ultralytics
streamlit
opencv-python-headless
pillow
numpy
gdown
```

Then, install the packages:

```bash
pip install -r requirements.txt
```

**4. Download Pre-trained Models**
The Streamlit application is configured to automatically download the necessary model weights (`.pt` and `.h5` files) from Google Drive on its first run using `gdown`. If you wish to download them manually, place them in the root directory of the project.

-----

## 🏃‍♀️ How to Use

1.  **Run the Streamlit Application**:
    Execute the following command in your terminal from the project's root directory:

    ```bash
    streamlit run app.py
    ```

2.  **Access the Web Interface**:
    Open the local URL provided by Streamlit (usually `http://localhost:8501`) in your web browser.

3.  **Upload and Analyze**:
    Click the "Browse files" button to upload an image. The application will process it and display the output with detected persons and their classified genders.

### Example Output

-----

## 📈 Future Improvements

  - **Real-time Video Processing**: Extend the functionality to support live video feeds from webcams or CCTV streams.
  - **Deployment**: Deploy the application on a cloud platform like AWS, Google Cloud, or Heroku for public access.
  - **Crowd Analytics**: Add features to count the number of people and calculate male-to-female ratios automatically.
  - **Alert System**: Implement an alert mechanism that triggers when an unusual gender ratio or crowd density is detected in a sensitive area.

-----
