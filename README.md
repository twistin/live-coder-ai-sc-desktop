# Live Coder AI — a language-driven companion for SuperCollider

A small desktop prototype (Electron + React) that lets a live coder describe, in natural language, what they are playing in SuperCollider. A large language model answers with a complementary musical idea written as executable SuperCollider code. With one click, that code is sent over OSC to the running SuperCollider session and starts sounding.

The question behind it: **can a text conversation act as a musical interface during a performance?** Can a performer "talk" to a co-player and hear the reply as sound, without leaving the flow of the set?

> **Status:** early prototype, built in May 2025. It works end to end on a local machine, but it is a proof of concept rather than a finished tool. See [Limitations](#limitations).

## How it works

```
 performer                 Electron app                    LLM (Gemini 2.0 Flash)
 ─────────                 ────────────                    ──────────────────────
 "slow F# minor drone,  →  prompt + system instructions  →  SuperCollider code block
  heavy reverb"                                             (basic UGens only)
                                │
                                ▼
                     review the code in the UI
                                │  click "send"
                                ▼
          OSC /execute_sc_code ──► SuperCollider (port 57120)
                                   OSCdef → interpreter.interpret(code)  → sound
                                │
                                └─► copy saved as supercollider_scripts/generated/*.scd
```

1. **Describe.** The performer types what is currently playing, or what they want next (for example, "I just started a dry kick and a repetitive hi-hat").
2. **Generate.** The main process sends the description to the Gemini API with instructions to reply with one self-contained SuperCollider snippet. The instructions favour basic UGens (`SinOsc`, `Saw`, `WhiteNoise`, `LPF`…) so the result sounds immediately, without sample files.
3. **Review.** The snippet appears in the app. Nothing reaches the audio server until the performer chooses to send it.
4. **Play.** The code is sent as a string in an OSC message to `/execute_sc_code`. A listener in SuperCollider (`supercollider_scripts/osc_listener.scd`) evaluates it inside a `try` block, so a faulty suggestion does not break the session.
5. **Keep.** Every snippet sent is also written to `supercollider_scripts/generated/` with a timestamp, so a session leaves a trace of the human–AI exchange. If a Firebase config is provided, prompts and replies are also logged to Firestore (optional).

## What this explores

- **Language as a control channel for music.** The performer's words become sound through the model. It is a very small instance of mapping between a symbolic channel (text) and a sonic one (synthesis code).
- **A human in the loop.** The model proposes and the performer decides. Generation is cheap, while sending to the audio server is an explicit musical act.
- **A traceable dialogue.** The saved `.scd` files form a record of what was asked and what was answered, which can be studied after a performance.

## Limitations

These are honest constraints of the current prototype, and also the most interesting directions for further work:

- **The model does not listen.** It only knows what the performer writes about the music. It receives no audio, no analysis features and no state from the SuperCollider server.
- **Interaction is turn-based, not real time.** The sound plays in real time once sent, but each reply takes a network round trip to the LLM (typically one to a few seconds). The app does not follow a tempo or a beat grid.
- **The SuperCollider → app channel is prepared but unused.** The app opens an OSC port (57121) for feedback, but nothing is sent back yet.
- **Executing generated code is a deliberate risk.** The listener runs whatever string it receives. Run it only on a local machine and read the code before sending it.
- The user interface is in Spanish.

## Possible next steps

- Send audio descriptors from SuperCollider (loudness, spectral centroid, onsets, pitch) back to the app, so the model's context includes what is actually sounding and not just a description.
- Replace whole-snippet generation with edits to named `Ndef`/`Pdef` layers, so the model can modify a running texture instead of only adding new ones.
- Use a local model to cut latency, and compare text-only prompts with prompts enriched by audio features.

## Running it

**Requirements:** Node.js 18+, SuperCollider 3.13+, a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

```bash
git clone https://github.com/twistin/live-coder-ai-sc-desktop.git
cd live-coder-ai-sc-desktop
npm install
cp .env.example .env      # then add your GEMINI_API_KEY
npm run build-react
npm start
```

In SuperCollider, open and evaluate `supercollider_scripts/osc_listener.scd`. It boots the server and registers the `/execute_sc_code` listener on port 57120.

Never commit your `.env` file. It is listed in `.gitignore`.

## Stack

Electron 30 · React 18 · webpack/Babel · `node-osc` · Gemini 2.0 Flash (REST) · Firebase Firestore (optional logging) · SuperCollider `OSCdef`.

## Author

Silvino Díaz Carreras ([twistores.vercel.app](https://twistores.vercel.app)). Classical guitarist, conservatory teacher, PhD candidate and live coder working with SuperCollider.

License: MIT.
