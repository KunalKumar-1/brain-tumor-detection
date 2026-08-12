# Brain Tumor MRI Classification

 **Brain Tumor MRI classification** with model predictions and Grad-CAM visualization.

## Features

* MRI image classification
* Prediction confidence and class probabilities
* Grad-CAM visualization
* Health check endpoint
* PNG response for Grad-CAM overlays

## Project Structure

```text
.
├── app
│   ├── __init__.py
│   ├── __pycache__
│   │   ├── __init__.cpython-313.pyc
│   │   └── model.cpython-313.pyc
│   ├── main.py
│   └── model.py
├── app.py
├── main.py
├── Notebook
│   └── InceptionV3_Brain_Tumor_MRI.ipynb
├── pyproject.toml
├── README.md
├── requirements.txt
├── saved_model
│   └── InceptionV3_Brain_Tumor_MRI.h5
└── uv.lock
```

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

```
uv sync
```

```bash
uv run app.py
```

The Project will be loaded at:

```text
http://localhost:7860
```
## Project Sample

![Project Sample](/images/sample2.png)
 
## API Endpoints

### `POST /predict`

Upload an MRI image to get the predicted tumor class, confidence, and probabilities.

### `POST /gradcam`

Upload an MRI image to generate a Grad-CAM overlay.

Optional query parameter:

```text
interpolant=0.5
```

Range: `0.0` – `1.0`

### `GET /health`

Returns the API status and available classes.

Example response:

```json
{
  "status": "ok",
  "classes": ["..."]
}
```

## Tech Stack

* Python
* FastAPI
* Pillow
* NumPy
* Uvicorn
* Grad-CAM
* Machine Learning model

## License

MIT
