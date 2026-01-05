# Oral Health Classifier API

A Flask API that uses CLIP to classify oral/tongue images as **healthy** or **unhealthy**.

## API Endpoints

### `GET /`
Health check - returns API status.

### `POST /predict`
Upload an image file for classification.

**Example (curl):**
```bash
curl -X POST -F "image=@photo.jpg" https://your-app.onrender.com/predict
```

### `POST /predict-base64`
Send a base64 encoded image.

**Example (JavaScript):**
```javascript
const response = await fetch('https://your-app.onrender.com/predict-base64', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({
        image: base64ImageString // Can include data:image/jpeg;base64, prefix
    })
});
const result = await response.json();
console.log(result);
// { classification: "HEALTHY", confidence: 72.5, healthy_probability: 72.5, unhealthy_probability: 27.5 }
```

## Response Format
```json
{
    "classification": "HEALTHY" or "UNHEALTHY",
    "confidence": 72.5,
    "healthy_probability": 72.5,
    "unhealthy_probability": 27.5
}
```

## Deploy to Render

1. Push this folder to a GitHub repository
2. Go to [render.com](https://render.com) → New → Web Service
3. Connect your GitHub repo
4. Render will auto-detect `render.yaml` and deploy

## Local Testing
```bash
pip install -r requirements.txt
python app.py
# API runs at http://localhost:5000
```
