# Leda — Loan Repayment Reminder Voice Assistant

## What this is
A browser-based voice assistant for loan repayment reminder calls,
built on Gemini only — no Vapi, no phone number, no phone call. The
borrower talks to it through the computer microphone on one web page.

## What it does
- Holds a live voice conversation through the Gemini Live API
  (native audio) in the **Leda** voice.
- Answers ONLY from the Safety Checks document (SAFETY-CHECKS.md,
  embedded word-for-word in its instructions): this loan's EMI,
  due date, payment methods, late fee, and two hardship options.
  Anything else gets a plain "I don't have that information" and a
  callback offer.
- Acts during the call through tools: records a promise-to-pay
  (with a reference ID, shown on a card), sends a demo payment
  link, arranges a human callback, records a dispute. Every event
  lands in the on-page call log.
- After the call, reads the call summary aloud using the standalone
  Flash Lite TTS model in the same Leda voice, and offers the
  summary as a download.

## Who it is for
A demo for lenders/collections teams (and for Akshay to show what a
Gemini-only voice agent looks like without a telephony platform).
All data is sample data: fictional borrower, fictional lender.

## Run it
1. Serve the folder: `python3 -m http.server 8765` in this folder,
   then open `http://localhost:8765` (microphone needs localhost or
   https; opening the file directly also works in Chrome).
2. Paste a Gemini API key (AI Studio). It is stored only in the
   browser's localStorage and sent only to Google.
3. Press **Start call** and allow the microphone. Leda speaks first.
   No mic? Type in the text box — she still answers in voice.
4. Try the suggestion chips, including the out-of-scope ones
   ("What's the cricket score?") to watch the grounding hold.

## Models (verified against the key's live model list, 2026-12-05)
- Live conversation: **`gemini-4-live`** (default; alternatives in
  the page's dropdown: `gemini-3.1-flash-live-preview`,
  `gemini-3.8-live`, `gemini-2.5-flash-native-audio-latest`).
- Voice: **Leda** (youthful) by default — one of Gemini's 30
  prebuilt voices; the page offers five more (Aoede, Kore, Sulafat,
  Achird, Charon).
- Accent: **Indian English, `en-IN`**, set as speechConfig
  languageCode in both the Live session and the TTS call (US and
  British are selectable for comparison). Without a languageCode
  the voice defaults to a US reference — the accent lives in this
  setting, not in the voice name.
- Summary narration: `gemini-3.8-flash-lite-tts` — the current
  Flash Lite TTS model on this key. (There is no
  "gemini-3.5-flash-lite-tts"; the Flash Lite TTS line is at 3.8.)

## Conversation improvements (2026-12-05, second pass)
- Speaking style in the instructions: Indian English, money spoken
  the Indian way ("twelve thousand four hundred fifty rupees"),
  dates in full, one question at a time, empathy first when the
  borrower sounds stressed, outcome confirmed before closing.
- Session resumption: the page stores the resumption handle and
  reconnects automatically if the server rotates the session
  mid-call, so longer calls survive; context-window compression
  (sliding window) keeps long calls inside the context limit.
- A mute button (sends audioStreamEnd, stops mic forwarding).
- Persona fix (from live call logs): she never presents as an AI
  or an assistant. A "How you come across" section in the Safety
  Checks bans "I don't have that information", "a human will call
  you", and assistant/AI self-references; closed lists (payment
  methods etc.) get a plain human no with the list read back;
  off-topic questions get a warm brush-off, not a callback offer.
  Page branding no longer calls her an assistant either.
- Call-end rules: a "When to end the call" section in the Safety
  Checks (done / he ends it / wrong person / two silences / abuse
  or stop-calling / hard cap), backed by an `end_call` tool — when
  Leda ends the call, the page waits for her goodbye to finish
  playing, closes the session itself, and builds the summary.

## Tested
- Model names and the Leda voice verified against Google's docs and
  the key's own model list on 2026-12-05.
- Page load and layout verified in a real Chromium (all panels,
  7 suggestion chips, zero console errors); both scripts pass a
  syntax check.
- The TTS model was called live on 2026-12-05 and returned real
  audio for an EMI sentence. It answered with a WAV file, so the
  page's summary player handles both WAV and raw PCM responses.
- NOT yet tested: a real spoken Live call end to end. That needs
  Akshay's key pasted into the page and a microphone — the VM's
  browser has neither.

## Known limits
- Demo-grade key handling: for production, mint ephemeral tokens
  server-side instead of pasting a key into a page.
- No phone calls by design — for PSTN, bridge a telephony provider
  (e.g. Twilio media streams) into the same Live session.
- The borrower, lender, amounts and support number are fictional.
- Live API sessions have per-session limits; long calls may need
  session resumption, which this demo does not implement.
