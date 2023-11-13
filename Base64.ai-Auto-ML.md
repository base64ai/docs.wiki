This document outlines creating machine learning models automatically with Base64.ai.

### 1. Environment Setup

##### 1.1. Docker

Install and run **Docker**: https://docs.docker.com/engine/install/

##### 1.2. Label Studio

Install **Label Studio** using one of the following methods:

- Docker container: https://github.com/HumanSignal/label-studio/blob/develop/README.md#install-locally-with-docker
- Locally with pip (requires Python 3.8 or above): https://github.com/HumanSignal/label-studio/blob/develop/README.md#install-locally-with-pip
- Deploy to Cloud (Heroku, Azure or Google Cloud): https://github.com/HumanSignal/label-studio/blob/develop/README.md#deploy-in-a-cloud-instance

### 2. Create Annotations

Annotations is a data file that shows the desired output in sample files. Machine Learning systems use annotations to create the model files.

##### 2.1. Open Label Studio:

On your web browser, navigate to the Label Studio web application (by default it is `http://localhost:8080`).

##### 2.2. Create a new project:

Log in to your Label Studio account or sign up if you do not have an account. Click on "Create" to begin.

##### 2.3. Define project name and description:

Provide a descriptive name for your project.

##### 2.4. Choose a project template:

Select a template that matches the type of labeling task you want to perform. Label Studio supports various templates like object detection, image classification, segmentation, etc.

##### 2.5. Create a labeling team:

Invite team members or collaborators to join the project.

##### 2.6. Annotate:

Annotate your data using UI.

##### 2.7. Export Annotations:

Once labeling is complete, export the annotation data as JSON. You will use this file for training.

### 3. Model Training

The following lines will start a Docker instance for training. Replace the following parameters:

* `$IMAGES_FOLDER`: Folder containing images (e.g., /home/user/images or C:\Users\user\images)
* `$ANNOTATION_JSON`: Full path to Label Studio JSON output file (e.g., /home/user/annotation.json or C:\Users\user\annotation.json). 
* `$CUSTOM_MODEL_TYPE`: Custom model type specified in Label Studio. Should be one of the following: object_detection, segmentation, classification, form
* `$CUSTOM_MODEL_FOLDER`: Folder to export the model files

#### 3.1. Training on CPU

```bash
docker run -d \
  -v $IMAGES_FOLDER:/opt/base64/model/images \
  -v $ANNOTATION_JSON:/opt/base64/model/labels \
  -e MODEL_TYPE=$CUSTOM_MODEL_TYPE \
  -e MODEL_OUTPUT=$CUSTOM_MODEL_FOLDER \
  us.gcr.io/base64ai/ml/trainer:cpu.latest
``` 

#### 3.2. Training on GPU

GPUs (Graphics Processing Unit) offer significantly higher machine learning performance. Base64.ai supports most commercially available GPUs for training and deployment.

If you want to use GPUs, add `--gpus all` parameter and use the GPU Docker image.

```bash
docker run -d \
  --gpus all \
  -v $IMAGES_FOLDER:/opt/base64/model/images \
  -v $ANNOTATION_JSON:/opt/base64/model/labels \
  -e MODEL_TYPE=$CUSTOM_MODEL_TYPE \
  -e MODEL_OUTPUT=$CUSTOM_MODEL_FOLDER \
  us.gcr.io/base64ai/ml/trainer:gpu.latest
``` 

### 4. Deployment

Select the host and port to serve your custom models:

* `$HOST`: The host IP address (e.g., 0.0.0.0 or 127.0.0.1 for local development)
* `$PORT`: TCP port number (e.g., 4064)

For `$CUSTOM_MODEL_TYPE` and `$CUSTOM_MODEL_FOLDER`, use the same parameters in Section 3.

#### 4.1. Deployment on CPU

```bash
docker run -d \
  -e HOST=$HOST \
  -e PORT=$PORT \
  -e MODEL_TYPE=$CUSTOM_MODEL_TYPE \                
  -e MODEL_FILES=$CUSTOM_MODEL_FOLDER \
  us.gcr.io/base64ai/ml/custom.deployment:cpu.latest
```

#### 4.2. Deployment on GPU

If you want to use GPUs, add `--gpus all` parameter and use the GPU Docker image.

```bash
docker run -d \
  --gpus all \
  -e HOST=$HOST \
  -e PORT=$PORT \
  -e MODEL_TYPE=$CUSTOM_MODEL_TYPE \                
  -e MODEL_FILES=$CUSTOM_MODEL_FOLDER \
  us.gcr.io/base64ai/ml/custom.deployment:gpu.latest
```

### 5. Inference

You may use your custom model via Base64.ai by sending a request to your model server (using the above parameters, it is http://127.0.0.1:3000/api/ml/scan)

In your Custom Model settings, add the model server URL to the Deployment page.

### 6. Support

Contact [Base64.ai Support](mailto:support@base64.ai) for questions.
