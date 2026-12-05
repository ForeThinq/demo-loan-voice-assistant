# Leda — Loan Repayment Reminder Voice Assistant

**What this is:** a browser-based voice assistant for loan repayment reminder calls, built on Gemini only — no telephony platform, no phone number, no phone call. The borrower talks to Leda through the microphone on one web page.

**What it does:** holds a live voice conversation (Gemini Live, native audio), answers only from a fixed Safety Checks document, acts during the call through tools — promise-to-pay, payment link, human callback, dispute, end call — and reads a spoken summary of the call afterwards.

**Who it is for:** lenders and collections teams who want to see what a Gemini-only voice agent looks like without a telephony platform, and anyone evaluating one. All borrower and lender data in the demo is sample and fictional.

**Live demo:** https://forethinq.github.io/demo-loan-voice-assistant/ — open the page, paste your own Gemini API key, press Start call.

![The Leda demo page](preview.png)

## How she behaves

- **Strict grounding.** Leda answers only from [SAFETY-CHECKS.md](SAFETY-CHECKS.md), embedded word-for-word in her instructions: this loan's EMI, due date, payment methods, late fee, and the two hardship options. She does not guess and does not use general knowledge.
- **Persona rules.** She is Leda from the NorthBridge Finance loans team — she never presents herself as an AI or an assistant, and the page does not call her one either. A loan question she cannot answer gets a human reply ("That I'd have to check — I can have someone from our team call you back about it"), a closed list gets a plain no with the list read back, and an off-topic question gets a warm brush-off, not a callback offer.
- **Tools she can use mid-call:** `log_promise_to_pay` (records the promise and shows a reference ID on a card), `request_payment_link`, `request_human_callback`, `mark_dispute`, `end_call`. Every event lands in the on-page call log.
- **Call-end rules.** Six written rules for when to end: done, he ends it, wrong person, two silences, abuse or "stop calling", and a hard cap once the outcome is set. When Leda ends the call, the page lets her goodbye finish playing, closes the session itself, and builds the summary.
- **Indian English.** The fixed Leda voice runs with speechConfig languageCode `en-IN` in both the Live session and the summary call — without it the voice defaults to a US reference. Money is spoken the Indian way ("twelve thousand four hundred fifty rupees"), dates in full, one question at a time.
- **Session resumption.** The page stores the resumption handle and reconnects automatically if the server rotates the session mid-call; sliding-window context compression keeps long calls inside the context limit. A mute button sends audioStreamEnd and stops mic forwarding.
- **Spoken summary.** After the call, the summary is read aloud in the same Leda voice by the standalone TTS model, and offered as a download.

## Run it

1. Open the **live demo** link above — or serve this folder locally: `python3 -m http.server 8765` in this folder, then open `http://localhost:8765` (the microphone needs localhost or https).
2. Paste a Gemini API key (from AI Studio). It is stored only in the browser's localStorage and sent only to Google.
3. Press **Start call** and allow the microphone. Leda speaks first. No mic? Type in the text box — she still answers in voice.
4. Try the suggestion chips, including the out-of-scope ones ("What's the cricket score?") to watch the grounding hold.

## Models

- Live conversation: **gemini-4-live** (default; the page's dropdown also offers gemini-3.1-flash-live-preview, gemini-3.8-live, gemini-2.5-flash-native-audio-latest).
- Voice: **Leda**, fixed — the only voice the page ships with. Accent: Indian English, `en-IN`.
- Summary narration: **gemini-3.8-flash-lite-tts**.

Model names and the Leda voice were verified against the key's live model list on 2026-12-05.

## Tested on

- 2026-12-05: page render verified in Chromium — all panels and the 7 suggestion chips, zero console errors.
- 2026-12-05: the TTS model was probed live and returned real audio for an EMI sentence (a WAV file — the summary player handles both WAV and raw PCM responses).
- 2026-12-05: Akshay ran live test calls himself; the persona and call-end fixes in the current version came from his call logs.
- Not done: a Rio-run end-to-end spoken Live test. That remaining live check is Akshay's — it needs his key pasted into the page and a microphone.

## Known limits

- The API key lives in the browser's localStorage. That is demo-grade: production should use server-minted ephemeral tokens instead of a pasted key.
- Session resumption works inside a call, not across page reloads — reload the page and the call starts over.
- Sample data only: the borrower, lender, amounts and support number are fictional.
- No phone calls by design — for PSTN, a telephony provider (e.g. Twilio media streams) would bridge into the same Live session.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole demo: page, Live session, tools, spoken summary |
| `SAFETY-CHECKS.md` | The only facts Leda may use — loan facts, conduct rules, call-end rules |
| `preview.png` | Screenshot of the demo page |
