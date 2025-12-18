# Live Lecture Transcription (Whisper Large V3 + BART Summary)

This project records microphone audio continuously, transcribes it using **Whisper Large V3 (Hugging Face)**, summarizes with **BART**, and saves outputs into session folders


---

## Project Structure

speech_to_text_accessibility/
    app/
    app.py
    live_transcription.py
    transcription.py
    summarizer.py
    storage.py
    sessions/ # auto-created
    requirements.txt
    Dockerfile
    README.md
    venv/ # local


---

## 1) Run Locally (Recommended)

### A) System dependencies (Ubuntu)
```bash
sudo apt update
sudo apt install -y \
  portaudio19-dev \
  libasound2-dev \
  alsa-utils \
  ffmpeg


cd ~/speech_to_text_accessibility
python3 -m venv venv
source venv/bin/activate


pip install --upgrade pip
pip install -r requirements.txt

##Run the Streamlit app

cd app
streamlit run app.py


Open your browser at:

http://localhost:8501


### Running Docker

docker build -t speech-accessibility .


docker run --rm -it \
  --device /dev/snd \
  -p 8501:8501 \
  -v "$(pwd)/app/sessions:/app/app/sessions" \
  speech-accessibility


Open:

http://localhost:8501