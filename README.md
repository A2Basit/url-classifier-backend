# URL Classifier Backend

A REST API that classifies URLs into categories using a pre-trained [FastText](https://fasttext.cc/) machine learning model. Built with Python and Flask.

## Features

- Classify any URL into a category with a confidence score
- Fast inference powered by FastText
- Input validation with meaningful error messages
- CORS enabled for cross-origin requests
- Docker support

## Tech Stack

- **Python 3.9+**
- **Flask** — lightweight web framework
- **FastText** — ML model for URL classification
- **flask-cors** — Cross-Origin Resource Sharing

## Prerequisites

- Python 3.9 or higher
- `g++` compiler (required by the `fasttext` library)
- The pre-trained model file: `fasttext_url_classifier_109k_version4_Dataset.ftz`

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/A2Basit/url-classifier-backend.git
   cd url-classifier-backend
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Place the model file** in the project root directory:

   ```
   fasttext_url_classifier_109k_version4_Dataset.ftz
   ```

## Running the Application

```bash
python index.py
```

The server starts on **http://localhost:5328** with debug mode enabled.

## API Reference

### Classify a URL

**POST** `/api/classify`

Classifies the given URL and returns the predicted category along with a confidence score.

**Request**

```http
POST /api/classify
Content-Type: application/json

{
  "url": "https://www.example.com"
}
```

**Success Response — 200 OK**

```json
{
  "category": "legitimate",
  "confidence": 0.9823,
  "url": "https://www.example.com"
}
```

**Error Responses**

| Status | Body | Reason |
|--------|------|--------|
| `400` | `{"error": "URL is required"}` | Missing `url` field in request body |
| `400` | `{"error": "Invalid URL format"}` | URL does not have a valid scheme and host |
| `500` | `{"error": "Model not loaded"}` | Model file could not be loaded at startup |
| `500` | `{"error": "<details>"}` | Unexpected error during classification |

## Running Tests

**Unit tests**

```bash
pytest tests/test_classifier.py
```

**With coverage report**

```bash
pytest --cov tests/
```

**Load / performance tests** (requires [Locust](https://locust.io/))

```bash
locust -f tests/locustfile.py -u 100 -r 10 -t 1m
```

## Docker

**Build the image**

```bash
docker build -t url-classifier-backend .
```

**Run the container**

```bash
docker run -p 5328:5328 url-classifier-backend
```

The API will be available at **http://localhost:5328**.

## Deployment

### Azure Web App

The repository includes a GitHub Actions workflow (`.github/workflows/main_urlclassifier.yml`) that automatically deploys to an Azure Web App on every push to the `main` branch.

### Render

A `render.yaml` configuration file is included for one-click deployment on [Render](https://render.com/).

## Project Structure

```
url-classifier-backend/
├── index.py                                          # Flask application & API endpoint
├── requirements.txt                                  # Python dependencies
├── Dockerfile                                        # Docker container configuration
├── render.yaml                                       # Render deployment configuration
├── fasttext_url_classifier_109k_version4_Dataset.ftz # Pre-trained FastText model
├── tests/
│   ├── test_classifier.py                            # Unit tests (pytest)
│   └── locustfile.py                                 # Load tests (Locust)
└── .github/
    └── workflows/
        └── main_urlclassifier.yml                    # CI/CD pipeline (Azure)
```

## License

This project is open source. See the repository for details.
