# AI Assistant for Computer

A Python desktop voice-assistant prototype with a graphical interface, speech recognition, text-to-speech, and Groq-powered AI responses. The code is organized into `main.py`, `groq_ai.py`, `recognition.py`, `speech_to_text.py`, and `voice_player.py`.

## Setup

Requirements: Python and the packages listed in `requirements.txt`.

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

Configure the required AI service credential locally before running the assistant. Keep credentials out of source control.

## Run

```bash
python main.py
```

The speech-recognition and voice playback behavior can be adjusted in their corresponding modules. `face.png` is the assistant's image asset, and the repository includes a Vosk model directory for offline speech-recognition experiments.
