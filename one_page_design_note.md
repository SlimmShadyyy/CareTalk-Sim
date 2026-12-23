# CareTalk Sim: Speaking with Margaret — Design Note

**Prototype Goal:** A low-friction, voice-first web simulation where aged-care students practice person-centered communication, informed consent, and dignity with "Margaret," a fictional 82-year-old resident with mild memory loss who is reluctant to shower. No real student or resident data is used or stored.

---

## 1. Key Design Choices

* **Voice-First, Accessibility-Ready Interface:** Built as a single, self-contained HTML/JavaScript application using the browser-native **Web Speech API** (`SpeechRecognition` for live voice input with interim captions and `speechSynthesis` for Margaret's spoken replies). A text-input fallback and message replay buttons ensure usability in noisy classrooms or unsupported browsers.
* **Structured JSON State Machine for Persona & Safety:** Every turn sends the full conversation history to a Gemini Flash-class model with a strict JSON schema returning `reply`, `mood` (*Guarded*, *Cautious*, *Comfortable*), `mood_reason`, `internal_cue`, `student_distressed`, and `support_message`. This guarantees Margaret remembers earlier promises/details, shifts her openness dynamically based on student pacing and tone, and reliably separates in-character dialogue from out-of-character safety intervention.
* **Explicit Student Distress Safeguard & Clean Resume:** If the student's latest turn signals genuine distress or panic, the model steps completely out of character, pauses inputs, and displays a calm **Simulation Paused — Facilitator Support** banner directing the student to their clinical trainer. Clicking *Resume Simulation* injects an internal facilitator marker into the context so the model does not re-trigger distress from earlier history.
* **Educator View & Debrief Rubric:** An optional **Educator View** toggle exposes Margaret's live mood and clinical reasoning for live demos or trainer observation. Ending a session triggers a dedicated debrief prompt evaluating **Communication**, **Consent**, and **Dignity**, anchored by specific quotes from the student's transcript.

---

## 2. Limitations

* **Browser Speech Variability:** Web Speech API voice quality and speech recognition accuracy vary across browsers and operating systems (best in Chrome/Edge). Synthesized voices can sound slightly flat compared to neural voices, and turn-taking is push-to-talk rather than full-duplex (no natural "barge-in" interruption).
* **Text-Only Distress & Tone Detection:** Because speech is transcribed to text before reaching the LLM, the system cannot yet detect acoustic cues such as a trembling voice, sighing, shouting, or crying.
* **Client-Side Prototype Architecture:** In this standalone prototype, API calls are made directly from the browser and session transcripts live only in memory. Production deployment requires a server-side proxy to protect API keys and enforce rate limits.
* **LLM Non-Determinism:** While structured schemas and prompt guardrails strongly constrain behavior, edge-case phrasing could occasionally misclassify mild frustration as distress or vice versa.

---

## 3. Estimated Cost per Session

Assuming a typical **5-minute practice session** (~10 conversational turns + 1 end-of-session debrief call):

| Component | Estimated Volume per Session | Unit Cost (Approx.) | Cost per Session |
| :--- | :--- | :--- | :--- |
| **Speech-to-Text & Text-to-Speech** (Web Speech API) | 10 turns | Free (browser-native) | USD 0.0000 |
| **LLM Input Tokens** (system prompt + growing history + debrief) | ~8,700 tokens | ~USD 0.10–0.30 / 1M tokens | USD 0.0009–0.0026 |
| **LLM Output Tokens** (structured JSON replies + debrief) | ~1,550 tokens | ~USD 0.40–2.50 / 1M tokens | USD 0.0006–0.0039 |
| **Total (Current Prototype)** | **~10,250 tokens** | — | **~USD 0.002 – 0.007** |

* **Scale Economics:** Less than **1 US cent per student session** (under USD 7 for 1,000 student sessions).
* **Production Audio Upgrade Option:** Replacing browser TTS/STT with a native real-time audio model or neural voice API would raise costs to roughly **USD 0.05 – 0.15 per 5-minute session**, while dramatically improving vocal warmth and emotional realism.

---

## 4. Next Steps

1. **Production Security & Hosting:** Move Gemini API calls behind a lightweight serverless backend (e.g., Cloud Run or Cloudflare Workers) with institution-level authentication and zero-retention logging.
2. **Real-Time Native Audio:** Migrate from Web Speech API to a low-latency multimodal audio API so Margaret can hear vocal tone/pacing directly and respond with natural warmth, pauses, and breathing.
3. **Clinical Co-Design & Validation:** Pilot with 5–10 aged-care educators and nursing students to calibrate Margaret's resistance thresholds, refine the distress classifier, and validate the Communication/Consent/Dignity rubric.
4. **Scenario Library & LMS Integration:** Expand beyond Margaret into a modular library (e.g., medication refusal, sundowning, family conflict) and export anonymized debrief summaries to campus LMS platforms (Canvas/Moodle).