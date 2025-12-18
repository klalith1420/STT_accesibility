FROM python:3.10-slim

# System deps:
# - portaudio + alsa for microphone via sounddevice
# - ffmpeg sometimes needed by audio models/tooling
# - git optional (some HF downloads use it rarely)
RUN apt-get update && apt-get install -y --no-install-recommends \
    portaudio19-dev \
    libasound2-dev \
    alsa-utils \
    ffmpeg \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python deps first (better caching)
COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy your app
COPY app/ /app/app/

# Streamlit config
ENV STREAMLIT_SERVER_ADDRESS=0.0.0.0
ENV STREAMLIT_SERVER_PORT=8501
ENV PYTHONUNBUFFERED=1

EXPOSE 8501

# Run Streamlit
CMD ["streamlit", "run", "app/app.py"]
