```markdown
# Voice Assistant Playground 🎙️

A collection of interactive Jupyter Notebook exercises that demonstrate how to build **real-time voice assistants** using OpenAI's latest audio APIs:

- **Whisper** (Speech-to-Text)  
- **GPT-4o / GPT-4.1-mini** (Intelligent response generation)  
- **TTS** (Text-to-Speech with natural voices)

Perfect for learning how to chain modern AI audio models into fully functional voice pipelines.

## Exercises Included

### Exercise 1: Basic Voice Q&A
Record → Transcribe with Whisper → Ask GPT → Speak answer aloud

### Exercise 2: Simple Voice Assistant (Loop-ready structure)
A clean, reusable voice assistant template you can expand into a full conversational agent.

### Exercise 3: Audio → Summarize → Translate → Speak
Advanced pipeline:
1. Record speech
2. Transcribe
3. Summarize content
4. Translate summary (e.g. to Kannada, Spanish, etc.)
5. Read translated summary aloud

Great for multilingual accessibility tools!

## Features

- Real-time microphone recording in notebook
- High-accuracy transcription with `gpt-4o-transcribe`
- Streaming TTS using the latest recommended OpenAI pattern
- Clean, modular, and well-commented code
- Easy to modify voices, languages, models

## Requirements

- Python 3.8+
- OpenAI API key with access to:
  - `gpt-4o-transcribe`
  - `gpt-4o-mini-tts`
  - `gpt-4.1-mini` or similar chat model
- Microphone (for recording)

## Setup

1. **Clone or download** this project
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Set your OpenAI API key:

```bash
export OPENAI_API_KEY="sk-..."
```

4. Run the notebook:

```bash
jupyter notebook "Voice Assistant.ipynb"
```

5. Execute cells one by one and **speak when prompted**!

## Example Use Cases

- Personal voice assistant prototype
- Language learning tool (hear translations spoken)
- Meeting note summarizer with translation
- Accessibility aid for multilingual users

## Notes

- Recording duration is currently fixed (4–5 seconds). You can modify `duration` parameter.
- Uses `sounddevice` for cross-platform microphone access.
- Audio files (`*.wav`) are saved temporarily in the working directory.

## Models Used

| Task              | Model                     | Notes                            |
|-------------------|---------------------------|----------------------------------|
| Transcription     | `gpt-4o-transcribe`       | Best accuracy                    |
| Chat / Summarize  | `gpt-4.1-mini`            | Fast and cost-effective          |
| Text-to-Speech    | `gpt-4o-mini-tts`         | Natural-sounding streaming voice |

Available TTS voices: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`

---

```

---

### `requirements.txt`

```txt
openai>=1.30.0
sounddevice>=0.4.6
numpy>=1.21.0
wave
jupyter
```

> **Note**: `wave` is part of Python's standard library — no need to install separately.

**Recommended full `requirements.txt` (with optional extras):**

```txt
openai>=1.50.0
sounddevice>=0.4.6
numpy>=1.21.0
scipy>=1.10.0
jupyterlab>=4.0.0
ipython>=8.0.0
```

You can generate this automatically later using:
```bash
pip freeze > requirements.txt
```

But the minimal version above is sufficient and clean.

---

```