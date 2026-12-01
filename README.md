# 🛰️ Satellite Road-Network Extractor with New-Road Change Alerts

An AI-powered satellite image analysis system that extracts road networks, detects potential newly constructed roads, measures infrastructure changes, and generates interactive visualizations and PDF reports.

## 📌 Overview

Monitoring road infrastructure development using satellite imagery is challenging. Manually comparing satellite images captured at different times requires significant time and effort.

**Satellite Road-Network Extractor** addresses this problem using Deep Learning and Computer Vision.

The project uses a U-Net semantic segmentation model to extract road networks from satellite images and compares images from different dates to identify potential new road construction.

It also provides an interactive Gradio dashboard for image analysis, road visualization, change detection, statistical measurements, and automated report generation.

## 🎯 Project Objectives

- Extract road networks from satellite imagery using Deep Learning.
- Train a U-Net model for semantic image segmentation.
- Compare older and newer satellite images.
- Detect potential newly appearing road segments.
- Estimate road length, changed area, and road-network statistics.
- Visualize road extraction and infrastructure changes.
- Generate downloadable PDF reports and ZIP result bundles.

## ✨ Key Features

### 1. AI-Based Road Extraction
- U-Net deep learning architecture.
- Binary semantic segmentation (Road and Background).
- Satellite image preprocessing and normalization.
- Road probability maps and segmentation masks.
- Road overlays and centerline extraction.

### 2. New-Road Change Detection
- Compare satellite images captured at different times.
- Automatic image registration using OpenCV ECC.
- Identify potential newly appearing road segments.
- Remove small noisy regions.
- Adjustable detection threshold and tolerance.
- Change severity classification (HIGH, MEDIUM, LOW).

### 3. Interactive Gradio Dashboard

The application includes five main sections:

| Dashboard Section | Functionality |
|---|---|
| Change Detection | Upload and compare older and newer satellite images |
| Road Extractor | Extract road networks and visualize segmentation results |
| Model Performance | View evaluation metrics, training curves, and prediction results |
| Session History | Track analyses performed during the current session |
| Guide | Understand system functionality and limitations |

### 4. Road Network Analytics
- Estimated road length.
- Road density.
- Number of junctions and dead ends.
- Connected road-network components.
- Changed pixel count and area.
- Region-wise change analysis.

### 5. Visualization and Comparison
- Before-and-after image comparison.
- Interactive comparison slider.
- Road segmentation overlays.
- New-road candidate visualization.
- Segment inspection.
- Threshold sensitivity charts.

### 6. Automated Report Generation
Export analysis results in multiple formats:

- PDF change detection report.
- ZIP result bundle.
- Road segmentation masks.
- Change overlays.
- CSV segment statistics.
- GeoJSON road-change regions.
- JSON analysis summary.

## 🧠 Model Architecture

This project uses **U-Net**, a convolutional neural network architecture designed for semantic image segmentation.

The architecture consists of:

1. Encoder – extracts image features.
2. Max Pooling – reduces spatial dimensions.
3. Bottleneck – learns deeper representations.
4. Decoder – reconstructs segmentation maps.
5. Skip Connections – preserve spatial information.
6. Final Convolution – generates road segmentation output.

**Model Input:** 256 × 256 × 3 RGB satellite image

**Model Output:** 256 × 256 × 1 road segmentation mask

### Training Configuration

| Parameter | Configuration |
|---|---|
| Model | U-Net |
| Framework | PyTorch |
| Input Size | 256 × 256 |
| Optimizer | Adam |
| Initial Learning Rate | 0.001 |
| Loss Function | 0.5 BCE + 0.5 Dice Loss |
| Train Split | 70% |
| Validation Split | 15% |
| Test Split | 15% |
| Prediction Threshold | 0.5 |

## 📊 Dataset

**DeepGlobe Road Extraction Dataset**

The project uses the DeepGlobe Road Extraction Dataset for supervised road segmentation.

Dataset characteristics:

- 6,226 labeled satellite image tiles.
- RGB satellite imagery.
- Original image dimensions: 1024 × 1024.
- Approximate original ground sampling distance: 0.5 metres/pixel.
- Corresponding road segmentation masks.

**Dataset Source:**  
https://www.kaggle.com/datasets/balraj98/deepglobe-road-extraction-dataset

### Dataset Labels

- White pixels represent roads.
- Black pixels represent background.

**Important:** DeepGlobe provides road segmentation labels, not temporal road-construction labels. A separate pair of satellite images is required for actual temporal change analysis.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Model Architecture | U-Net |
| Computer Vision | OpenCV |
| Numerical Processing | NumPy, Pandas |
| Image Processing | Pillow, Scikit-image |
| Data Augmentation | Albumentations |
| Visualization | Matplotlib, Plotly |
| Geospatial Processing | Rasterio, GeoPandas, Shapely, PyProj |
| Interactive Dashboard | Gradio |
| PDF Generation | ReportLab |
| Development Environment | Google Colab |
| Dataset | DeepGlobe Road Extraction |

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/toshal07/Satellite-Road-Network-Extractor-with-New-Road-Change-Alerts.git
```

```bash
cd Satellite-Road-Network-Extractor
```

### 2. Open the Google Colab Notebook

Upload the project notebook to Google Colab or open it directly from your GitHub repository.

### 3. Enable GPU

In Google Colab:

1. Open Runtime.
2. Select Change runtime type.
3. Select GPU as the hardware accelerator.
4. Save the configuration.

### 4. Install Dependencies

Run the notebook's environment setup cells to install the required Python libraries.

### 5. Configure Kaggle API

1. Create a Kaggle account.
2. Generate your Kaggle API token.
3. Upload `kaggle.json` when prompted by the notebook.
4. Download and extract the DeepGlobe dataset.

Never commit your Kaggle API credentials to GitHub.

### 6. Train the Model

Execute the notebook cells sequentially.

The training workflow includes:

- Dataset preparation.
- Image-mask matching.
- Exploratory data analysis.
- Image preprocessing.
- Data augmentation.
- U-Net model development.
- Model training and validation.
- Model checkpoint saving.
- Test evaluation.

### 7. Launch the Dashboard

After training the model and completing the required setup cells, execute the dashboard launch cell.

The Gradio application provides a public temporary sharing link or an inline dashboard in Google Colab.

## 🔄 Project Workflow

```text
Satellite Image Dataset
          |
          v
   Data Preprocessing
          |
          v
    Image Augmentation
          |
          v
     U-Net Training
          |
          v
   Road Segmentation
          |
          v
  Old and New Images
          |
          v
 Image Registration (ECC)
          |
          v
    Road Comparison
          |
          v
   Change Detection
          |
          v
 Road Statistics and Analysis
          |
          v
 Interactive Gradio Dashboard
          |
          v
    PDF and ZIP Reports
```

## 📈 Evaluation Metrics

The model uses the following metrics to evaluate road segmentation performance:

- Accuracy
- Precision
- Recall
- F1 Score
- Intersection over Union (IoU)
- Dice Coefficient

IoU and Dice are particularly useful for evaluating segmentation overlap.

Actual evaluation values should be obtained by running the notebook on the test dataset.

## 🌍 Geospatial Analysis

The system supports optional geospatial information for road-change visualization.

When a valid geographical bounding box is supplied, detected regions can be represented using geographic coordinates and exported as GeoJSON.

Supported concepts include:

- Latitude and longitude.
- Coordinate Reference Systems (CRS).
- Ground Sampling Distance (GSD).
- GeoTIFF imagery.
- Raster transformations.
- GeoJSON export.

## ⚠️ Limitations

- Detection quality depends on satellite image resolution, quality, and model performance.
- Temporal images must represent the same geographical area.
- Image registration is required to reduce false changes caused by misalignment.
- Ordinary JPG images do not necessarily contain geographic coordinates.
- Physical road-length estimation requires a known and appropriate ground sampling distance.
- HIGH, MEDIUM, and LOW alerts represent detected change size, not verified construction confidence.
- Detected road changes must be visually verified before being considered confirmed construction.
- The simulated demo pair is intended for pipeline testing, not proof of real-world road construction detection.

## 🚀 Future Enhancements

- Integration with real-time satellite imagery sources.
- Automated geographical change monitoring.
- Improved road-network extraction accuracy.
- GIS-based infrastructure monitoring.
- Cloud-based model deployment.
- Automated geographical alert notifications.
- Large-scale road infrastructure analysis.

## 👨‍💻 Author

**Toshal Mahajan**

B.Tech Computer Science and Engineering | Generative AI

GitHub: https://github.com/toshal07

## ⭐ Acknowledgements

- DeepGlobe Road Extraction Dataset.
- PyTorch and the open-source deep learning community.
- OpenCV Computer Vision Library.
- Google Colab.
- Gradio.

---

**If you find this project interesting, consider giving the repository a ⭐ on GitHub!**
