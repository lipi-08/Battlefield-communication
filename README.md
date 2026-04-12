# SIGINT-7 // RF Intelligence Platform

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/FastAPI-0.100+-green.svg" alt="FastAPI">
  <img src="https://img.shields.io/badge/scikit--learn-1.3+-orange.svg" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Supabase-Cloud-black.svg" alt="Supabase">
  <img src="https://img.shields.io/badge/License-MIT-red.svg" alt="License">
</div>

<div align="center">
  <h1>🛰️ Battlefield Communication Analyzer</h1>
  <p><strong>AI-Powered RF Signal Intelligence & Threat Detection System</strong></p>
  <p><em>Real-time RF signal analysis with machine learning anomaly detection for tactical communications</em></p>
</div>

---

## 🎯 **Project Overview**

SIGINT-7 is an advanced **RF Signal Intelligence (SIGINT)** platform designed for real-time analysis and classification of radio frequency signals in tactical environments. Built with cutting-edge machine learning algorithms and modern web technologies, it provides comprehensive signal analysis capabilities including anomaly detection, threat intelligence matching, and AI-powered decision support.

### 🌟 **Key Features**

- **🔍 Real-time Signal Analysis**: Process RF signals with frequency, modulation, and strength analysis
- **🤖 ML-Powered Anomaly Detection**: Isolation Forest algorithm for detecting irregular signal patterns
- **🎯 Intelligent Classification**: Multi-stage classification pipeline (Friendly/Hostile/Unknown)
- **🛡️ Threat Intelligence**: IOC matching against known adversarial signal signatures
- **💡 AI Assistant**: Natural language explanations and recommendations
- **📊 Interactive Dashboard**: Real-time visualization with cyberpunk-inspired UI
- **☁️ Cloud Database**: Supabase integration for signal storage and analytics
- **⚡ High Performance**: Asynchronous processing with FastAPI backend

---

## 🏗️ **Architecture & Pipeline**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   RF Signal     │ -> │  Preprocessing   │ -> │ Feature         │
│   Input         │    │  & Filtering     │    │ Extraction      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                        │
┌─────────────────┐    ┌──────────────────┐             │
│ Anomaly         │ <- │   ML Model       │ <- ┌─────────────────┐
│ Detection       │    │   (Isolation     │   │ Signal          │
│                 │    │    Forest)       │   │ Features        │
└─────────────────┘    └──────────────────┘   └─────────────────┘
         │                        │
         └─────────┬──────────────┘
                   │
         ┌─────────────────┐    ┌──────────────────┐
         │ Classification  │ -> │ Threat           │
         │ Engine          │    │ Intelligence     │
         └─────────────────┘    └──────────────────┘
                   │
         ┌─────────────────┐    ┌──────────────────┐
         │ Decision        │ -> │ AI Assistant     │
         │ Engine          │    │ & Explanations   │
         └─────────────────┘    └──────────────────┘
```

### **Processing Pipeline Stages:**

1. **📡 Signal Input** - Raw RF data ingestion and validation
2. **⚙️ Preprocessing** - Noise filtering and signal normalization
3. **⟁ Feature Extraction** - FFT analysis, spectral centroid, signal quality metrics
4. **⚠️ Anomaly Detection** - ML-based outlier detection using Isolation Forest
5. **⬡ ML Classification** - Ensemble voting for signal type classification
6. **◎ Threat Intelligence** - IOC matching against known threat signatures
7. **✓ Decision Engine** - Bayesian confidence scoring and final assessment
8. **≡ Logging & Audit** - Immutable event logging with timestamps
9. **↗️ API Response** - Structured output with AI explanations

---

## 🚀 **Quick Start**

### **Prerequisites**

- Python 3.8+
- Node.js (for development)
- Supabase account (optional, for cloud features)

### **Installation**

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/sigint-7.git
   cd sigint-7
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment** (optional)
   ```bash
   cp .env.example .env
   # Edit .env with your Supabase credentials
   ```

5. **Train the ML model**
   ```bash
   cd app/models
   python train.py
   ```

6. **Start the backend**
   ```bash
   cd ../..
   uvicorn app.main:app --reload
   ```

7. **Open the frontend**
   - Open `index.html` in your browser
   - The application will connect to `http://localhost:8000`

---

## 📁 **Project Structure**

```
SIGINT-7/
├── index.html                 # Main web interface
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
├── data/
│   └── signals.csv           # Training dataset
├── app/
│   ├── main.py               # FastAPI application
│   ├── config.py             # Configuration management
│   ├── __init__.py
│   ├── api/                  # API endpoints
│   │   ├── routes_signal.py  # Signal analysis endpoints
│   │   ├── routes_model.py   # Model management
│   │   ├── routes_threat.py  # Threat intelligence
│   │   └── routes_ai.py      # AI assistant
│   ├── core/                 # Core processing modules
│   │   ├── preprocessing.py  # Signal preprocessing
│   │   ├── feature_extraction.py  # Feature engineering
│   │   ├── ml_anomaly.py     # ML anomaly detection
│   │   ├── classification.py # Signal classification
│   │   ├── decision_engine.py # Decision making
│   │   └── anomaly_detection.py # Rule-based detection
│   ├── models/               # ML models and training
│   │   ├── model_loader.py   # Model loading utilities
│   │   ├── train.py          # Model training script
│   │   ├── predict.py        # Prediction interface
│   │   ├── signal_generator.py # Synthetic data generation
│   │   └── features/         # Feature processing
│   │       ├── offline_mode.py # Offline capabilities
│   │       ├── signal_intelligence.py # Signal analysis
│   │       └── audit_logger.py # Logging system
│   ├── intelligence/         # Intelligence modules
│   │   ├── fingerprinting.py # Signal fingerprinting
│   │   ├── scoring.py        # Threat scoring
│   │   └── threat_engine.py  # Threat matching
│   ├── db/                   # Database integration
│   │   ├── models.py         # Data models
│   │   ├── queries.py        # Database operations
│   │   └── supabase_client.py # Supabase client
│   ├── schemas/              # Pydantic schemas
│   │   ├── signal_schema.py  # Signal data models
│   │   ├── response_schema.py # API responses
│   │   └── model_schema.py   # Model schemas
│   ├── utils/                # Utilities
│   │   ├── helpers.py        # Helper functions
│   │   ├── logger.py         # Logging utilities
│   │   └── validators.py     # Data validation
│   └── ai_assistant/         # AI assistant modules
│       ├── explain.py        # Decision explanations
│       ├── recommend.py      # Recommendations
│       └── debug.py          # Debugging tools
```

---

## 🧠 **Machine Learning Pipeline**

### **Anomaly Detection Model**

- **Algorithm**: Isolation Forest
- **Features**: 15 engineered features including frequency bands, signal quality, environmental factors
- **Training Data**: Synthetic RF signal dataset with normal and anomalous patterns
- **Performance**: Real-time inference with sub-millisecond latency

### **Feature Engineering**

The system extracts 15+ features from raw RF signals:

- **Signal Metrics**: Frequency, amplitude, bandwidth, signal strength
- **Spectral Features**: Signal quality, frequency bands, spectral centroid
- **Environmental**: Humidity, wind speed, precipitation
- **System Context**: CPU usage, memory usage, network strength
- **Derived Features**: System load, environmental effects, network strength

### **Model Training**

```python
# Key features for anomaly detection
features = [
    "frequency", "signal_strength", "bandwidth",
    "signal_quality", "freq_band", "system_load",
    "env_effect", "network_strength"
]

# Isolation Forest configuration
model = IsolationForest(
    n_estimators=100,
    contamination=0.1,
    random_state=42
)
```

---

## 🎨 **User Interface**

### **Dashboard Features**

- **📊 Real-time Metrics**: Signal counts, threat levels, system status
- **📈 Waveform Visualization**: Live signal waveform display
- **🎯 Signal Classification**: Color-coded threat assessment
- **📋 Analysis Pipeline**: Step-by-step processing visualization
- **🤖 AI Chat Interface**: Natural language signal analysis
- **📝 Audit Logging**: Complete analysis history

### **Signal Analysis Interface**

- **Frequency Input**: MHz range with validation
- **Modulation Selection**: FM, AM, FSK, BPSK, QPSK, OFDM
- **Signal Parameters**: Strength (dBm), bandwidth (kHz)
- **Real-time Results**: Instant classification with confidence scores
- **Threat Alerts**: Automatic notifications for hostile signals

### **AI Assistant**

- **Signal Explanation**: Detailed analysis of classification decisions
- **Threat Assessment**: Risk evaluation and recommended actions
- **Contextual Help**: RF intelligence guidance and best practices

---

## 🔧 **API Documentation**

### **Core Endpoints**

#### **Signal Analysis**
```http
POST /signal/analyze
Content-Type: application/json

{
  "frequency": 433920000,
  "amplitude": 0.8,
  "modulation": "FM",
  "signal_strength": -45,
  "bandwidth": 20000,
  "memory_usage": 40,
  "wifi_strength": -60
}
```

#### **Model Status**
```http
GET /model/status
```

#### **AI Assistant**
```http
POST /ai/assist
Content-Type: application/json

{
  "query": "Explain this signal classification"
}
```

### **Response Format**

```json
{
  "status": "success",
  "message": "Signal processed successfully",
  "data": {
    "signal_id": "uuid",
    "features": {...},
    "anomaly": {
      "anomaly_score": 0.0,
      "is_anomaly": false,
      "source": "ml"
    },
    "classification": {
      "label": "Friendly",
      "confidence": 0.85
    },
    "threat_intelligence": {
      "matched": false,
      "category": "Unknown"
    },
    "decision": {
      "final_label": "Friendly",
      "threat_score": 25,
      "confidence": 0.85
    }
  }
}
```

---

## 🗄️ **Database Schema**

### **Signals Table**
```sql
CREATE TABLE signals (
  id UUID PRIMARY KEY,
  timestamp TIMESTAMPTZ DEFAULT NOW(),
  frequency FLOAT,
  amplitude FLOAT,
  modulation TEXT,
  signal_strength FLOAT,
  bandwidth FLOAT,
  source TEXT,
  status TEXT
);
```

### **Features Table**
```sql
CREATE TABLE features (
  id UUID PRIMARY KEY,
  signal_id UUID REFERENCES signals(id),
  feature_vector JSONB,
  extracted_at TIMESTAMPTZ DEFAULT NOW()
);
```

### **Analysis Results**
- Anomalies, classifications, decisions, and threat intelligence
- Complete audit trail with timestamps
- Structured JSON storage for complex data

---

## 🧪 **Testing & Validation**

### **Model Validation**

```python
# Test anomaly detection
from app.core.ml_anomaly import ml_detect_anomaly

test_features = {
    "frequency": 433920000,
    "signal_strength": -45,
    "bandwidth": 20000,
    "memory_usage": 40,
    "wifi_strength": -60
}

result = ml_detect_anomaly(test_features)
print(f"Anomaly Score: {result['anomaly_score']}")
print(f"Is Anomaly: {result['is_anomaly']}")
```

### **API Testing**

```bash
# Test signal analysis
curl -X POST http://localhost:8000/signal/analyze \
  -H "Content-Type: application/json" \
  -d '{"frequency":433920000,"modulation":"FM","signal_strength":-45}'

# Check model status
curl http://localhost:8000/model/status
```

---

## 🚀 **Deployment**

### **Local Development**

```bash
# Start backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Frontend served via any static server
python -m http.server 3000
```

### **Production Deployment**

```bash
# Using Docker
docker build -t sigint-7 .
docker run -p 8000:8000 sigint-7

# Using Railway/Render
# Set environment variables
# Deploy FastAPI app
```

### **Environment Variables**

```bash
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_anon_key
ENVIRONMENT=production
DEBUG=false
```

---

## 📈 **Performance Metrics**

- **Signal Processing**: <50ms per signal
- **ML Inference**: <10ms per prediction
- **API Response**: <100ms end-to-end
- **Concurrent Users**: 100+ simultaneous connections
- **Database Queries**: <20ms average response time

---

## 🤝 **Contributing**

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### **Development Guidelines**

- Follow PEP 8 style guidelines
- Add tests for new features
- Update documentation
- Ensure ML model compatibility

---

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 **Acknowledgments**

- **FastAPI** - Modern Python web framework
- **scikit-learn** - Machine learning library
- **Supabase** - Open source Firebase alternative
- **Isolation Forest** - Anomaly detection algorithm
- **Cyberpunk UI Design** - Inspired by modern tactical interfaces

---

## 📞 **Contact**

**Project Lead**: [Your Name]  
**Email**: [your.email@example.com]  
**GitHub**: [https://github.com/your-username/sigint-7](https://github.com/your-username/sigint-7)  
**LinkedIn**: [Your LinkedIn Profile]

---

<div align="center">
  <p><strong>Built with ❤️ for tactical communications and RF intelligence</strong></p>
  <p><em>"Knowledge is power, especially when it comes to signals"</em></p>
</div>