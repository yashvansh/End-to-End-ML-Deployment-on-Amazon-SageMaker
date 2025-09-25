# 🤖 SageMaker SKLearn End-to-End Model Deployment for Robotics ML

This repository showcases a fully automated **Machine Learning Operations (MLOps) pipeline** designed for cloud-integrated systems. This architecture is specifically ideal for handling real-time **Information Extraction** tasks, such as those required by autonomous mobile robots (AMRs).

The project demonstrates expertise in transitioning local data processes to a scalable, production-ready cloud environment managed entirely through the **SageMaker Python SDK**.

---

## ✨ Project Features

| Feature | Benefit & Implementation |
| :--- | :--- |
| **Cloud-Native Training** | Model training is executed efficiently on a managed SageMaker instance (`ml.m5.large`) using the specialized **SKLearn Estimator**. |
| **Automated Data Flow** | Handles secure data staging to and retrieval from **Amazon S3**, which acts as the central data lake. |
| **Production Deployment** | Deploys the trained model to a high-availability, low-latency **REST API endpoint** (`ml.m4.xlarge`), suitable for real-time inference requests from a robotics system. |
| **Modular Architecture** | Uses a compliant, separate training script (`script.py`) containing all core ML logic, facilitating clear separation between code and infrastructure. |
| **Cost Optimization** | Implements **AWS Spot Instances** for cost-efficient training and includes explicit resource cleanup logic to prevent unnecessary cloud charges. |
| **Inference Readiness** | The deployed endpoint serves as a direct, scalable solution for extracting required information (e.g., classifying data from images) for mobile operations. |

---

## 🛠 Prerequisites

To successfully clone and run this project, you need:

1.  **AWS Account:** With billing enabled.
2.  **AWS CLI Configured:** Ensure your IAM user's Access Key and Secret Key are configured locally via `aws configure` to allow programmatic access.
3.  **Python Environment:** A Conda or virtual environment with the following necessary libraries:
    * `sagemaker`
    * `boto3`
    * `pandas`
    * `scikit-learn`
    * `joblib`

---

## 📂 Project Structure

| File/Component | Description |
| :--- | :--- |
| `main_notebook.py` | **The Orchestrating Script:** Executes the entire MLOps pipeline sequence: Data loading, S3 upload (`sess.upload_data()`), Estimator configuration, deployment (`SKLearnModel.deploy()`), and final inference testing and cleanup. |
| `script.py` | **The Core ML Logic:** This script runs inside the remote SageMaker container. It includes the main training loop, data reading via `argparse`, model serialization (`joblib.dump`), and the crucial **`model_fn(model_dir)`** required for the endpoint to load the model for serving. |
| `mob_price_classification_train.csv` | The sample dataset used for training the Random Forest Classifier. |

---

## 🚀 Getting Started

1.  **Clone** the repository to your local machine.
2.  **Install dependencies** in your virtual environment.
3.  **Review and update** placeholder values in `main_notebook.py` (e.g., your IAM Role ARN and S3 bucket name).
4.  **Execute:** Run the primary script:
    ```bash
    python main_notebook.py
    ```

⚠️ **Important Note:** Remember to verify that the final endpoint is deleted after testing (the script includes this step) to avoid unnecessary cloud charges!
