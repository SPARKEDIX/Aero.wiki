# Architecture & How It Works

AERO AI is built to be fast, lightweight, and easy to run on everyday Android phones. Here is a simple breakdown of how everything connects under the hood.

---

## How AERO Works (Step-by-Step)

1. **You Speak (Input):** AERO listens for your voice command using the phone's microphone.
2. **Wake-Word & VAD:** Voice Activity Detection (VAD) filters out background noise and figures out when you start and stop speaking.
3. **AI Processing (The Brain):** Your command is sent to a fast, free-tier AI model (LLM) that understands what you want.
4. **Action or Answer:**
   * If you asked a question, it generates a short, natural reply.
   * If you gave a command (like opening an app or checking Gmail/Spotify), the Task Router triggers it.
5. **Voice Reply (Output):** The response is converted back to audio using Text-to-Speech (TTS) and spoken to you.

---

## Main Components

| Component | What It Does |
| :--- | :--- |
| **Voice Listener** | Captures your speech and ignores background noise |
| **AI Brain (LLM)** | Understands your intent and writes the response |
| **Task Router** | Connects AERO to apps like Gmail, Spotify, and phone controls |
| **TTS Engine** | Turns AERO's text reply into spoken voice |

---

*Next: **Page 3 — Installation & Setup Guide***