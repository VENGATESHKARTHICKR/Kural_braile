# 🎙️ Speech to Braille Converter

An AI-powered Speech-to-Braille conversion system that converts spoken audio into text, translates the text when required, and finally converts it into Braille.

The project uses Automatic Speech Recognition (ASR), Natural Language Processing (NLP), and Text-to-Speech related technologies to provide an accessible solution for visually impaired users.

---

## 🚀 Features

- 🎤 Convert speech/audio into text
- 🤖 Speech recognition using Faster Whisper
- 🌐 Language translation support
- ⠿ Convert text into Braille
- 🔊 Audio processing support
- 📁 Upload and process audio files
- ⚡ FastAPI backend integration
- 🧠 AI-powered language processing
- 🎵 Supports `.wav` audio files

---

## 🛠️ Technologies Used

### Programming Language
- Python

### AI & Machine Learning
- Faster Whisper
- OpenAI Whisper
- PyTorch
- Transformers

### Audio Processing
- Librosa
- SoundDevice
- SciPy
- SoundFile
- Torchaudio

### NLP & Translation
- Transformers
- SentencePiece
- Sacremoses
- Num2Words

### Backend
- FastAPI

---

## 📂 Project Structure

```text
speech-to-braille/
│
├── fastapibackend/          # FastAPI backend files
│
├── frontendn/               # Frontend application
│
├── uploads/                 # Uploaded audio files
│
├── __pycache__/             # Python cache files
│
├── braille_converter.py     # Converts text into Braille
│
├── transcription.py         # Converts speech/audio into text
│
├── translation.py           # Handles language translation
│
├── pipeline.py              # Main processing pipeline
│
├── requirements.txt         # Required Python libraries
│
├── M1F1-int16-Afsp.wav      # Sample audio file
├── harvard.wav              # Sample audio file
├── jackhammer.wav           # Sample audio file
│
└── README.md                # Project documentation
