# DevMentor — AI-Assisted Learning Platform

**Milestone 5 Final Capstone · Full Stack + AI Engineering Program (Cohort 10)**
**Flavour B — Developer Learning Companion**

DevMentor helps engineers learn a new tech stack from their own material. Upload documentation PDFs, course notes or technical books, and DevMentor turns them into an active learning system: grounded chat with citations, flashcards and quizzes, voice Q&A, and an AI study planner that builds a topic-by-topic revision schedule.

| | |
|---|---|
| **Live app** | https://client-blue-gamma-25.vercel.app |
| **API** | https://devmentor-m5-api.onrender.com/api/health |
| **Demo video** | [Watch on Google Drive](https://drive.google.com/file/d/1svNNNTvj7mJbtCQbHrimbyd6XNEZCmoP/view?usp=sharing) |
| **Author** | Khushi Patel |

> The API runs on Render's free tier and sleeps when idle. The first request after a pause can take up to about 50 seconds while it wakes up.

### Test credentials (two accounts)

| Account | Email | Password |
|---|---|---|
| User A | `demo.a@devmentor.app` | `DemoPass123` |
| User B | `demo.b@devmentor.app` | `DemoPass123` |

Log in as User A, upload a PDF, then log in as User B: User B cannot see any of User A's data.

---

## Features

### Authentication and multi-user data
- Register and log in with **bcrypt** password hashing and **JWT** (7-day expiry)
- Protected routes on the **frontend** (`ProtectedRoute`) and the **API** (`protect` middleware)
- Session persists across refresh (token in `localStorage`, restored via `GET /api/auth/me`); logout clears it and redirects to login
- **Every** query is scoped to the logged-in user: documents, conversations, flashcards, quizzes, attempts and study tasks. Requests for another user's data return `404`

### Document pipeline (RAG)
- PDF upload → text extraction **per page** → chunking → embeddings → **Pinecone**
- Chunking: **1,000 characters with 200 overlap**, done inside each page so every chunk keeps an exact page number
- Embeddings use Pinecone's integrated `llama-text-embed-v2` model
- Each user's chunks live in **their own Pinecone namespace**, so a search can never return another user's material
- Document library with status (`processing` / `ready` / `failed`) and delete (removes the chunks from Pinecone too)

### Chat with your documents
- **Streaming** answers via the **Vercel AI SDK** (`streamText` on Express, `useChat` in React)
- **Visible citations**: each answer lists the document title and page it used, and only sources the model actually cited are shown
- **Honest fallback**: if the material does not contain the answer, the app says *"I couldn't find this in your uploaded material."*
- A **relevance threshold (0.25)** tuned from measured similarity scores: relevant chunks scored above 0.30, unrelated ones below 0.19, so weak matches are never shown or sent to the model
- Scope a chat to **one document or all documents**
- Conversation memory within a session; conversations are **saved to MongoDB and reloadable**
- Markdown rendering, loading, streaming and error states

### Flashcards and quizzes (structured output)
- Generate from a **document** or a **topic**, validated by **Zod** schemas (`generateText` + `Output.object`)
- Flashcards: flip, mark *I knew it* / *Still learning*, and a **review queue** that repeats unknown cards
- Quizzes: at least 5 multiple-choice questions with correct answers, explanations and page references
  - Answers are **hidden from the browser** until submission
  - **Server-side scoring**, with attempt **history** stored per user
- "View raw JSON" shows the structured output exactly as the model returned it

### Voice mode
- Record in the browser → transcribe with **Whisper** (Groq) → grounded answer → spoken with the browser's text-to-speech
- Visible states: **recording, transcribing, thinking, speaking**
- Graceful failure for a blocked microphone, unsupported browser, too-short recording, silence and transcription errors
- Recordings are capped at 30 seconds

### Study plan agent (tool calling)
- Four tools the model decides to call: `get_schedule`, `search_notes`, `create_study_task`, `update_task`
- **Multi-step reasoning** (up to 10 steps): "I have 5 days before my interview, plan my revision" → the agent checks the schedule, reads the notes and creates dated tasks
- **Tool-call transparency**: the UI shows each tool, its arguments, live status ("Reading your notes…") and its result
- **Failure recovery**: tool errors are returned to the model as data, shown in red in the UI, and the agent recovers (for example by re-reading the schedule)
- The agent and the dashboard share one task service, so **chat and dashboard stay in sync**. Tasks the agent creates appear live, with an "AI" badge, and remain fully editable

### Stretch goals (all five)
- **Spaced repetition:** Leitner boxes 1–5; correct cards return after 1, 2, 4, 7 or 14 days, missed cards go back to box 1
- **Hybrid search:** semantic + BM25 keyword search merged with reciprocal rank fusion, gated by the semantic relevance threshold
- **Streaming tool-call status:** the agent shows live status such as "Reading your notes..."
- **Shareable quiz links:** random UUID links, owner can stop sharing, public visitors get server-side scoring, rate limited by IP
- **Groundedness evaluator:** a judge model scores each answer 1–5 against its sources (on demand, cached, Zod validated)

### Frontend quality
- React (Vite) with Context for auth, and reusable components (for example one `GeneratorForm` for flashcards and quizzes)
- shadcn/ui (Radix) + Tailwind CSS, responsive from phone to desktop
- Loading skeletons, empty states and error states throughout
- Accessibility: labelled inputs, `fieldset`/`legend` quiz questions, `aria-live` status updates, keyboard-operable flashcards

---

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>React + Vite<br/>shadcn/ui] -- JWT --> API[Express API<br/>Render]
    API --> M[(MongoDB Atlas<br/>users, documents, chats,<br/>decks, quizzes, attempts, tasks)]
    API --> P[(Pinecone<br/>chunks + embeddings<br/>one namespace per user)]
    API --> G[Groq<br/>gpt-oss-120b<br/>Whisper]
    U -. speech .-> TTS[Browser text-to-speech]
```

### One question, end to end

```mermaid
sequenceDiagram
    participant R as React (useChat)
    participant E as Express
    participant P as Pinecone
    participant G as Groq
    Note over E,P: Upload (once): PDF → pages → 1,000/200 chunks → Pinecone embeds them
    R->>E: POST /api/chat (question, JWT)
    E->>P: search the user's namespace, top 5
    P-->>E: chunks + similarity scores
    E->>E: drop chunks below 0.25, number them [1]…[5]
    E->>G: system prompt + numbered chunks + last 10 messages
    E-->>R: stream: sources first, then the answer word by word
    R->>R: render Markdown and show cited sources (title + page)
    E->>E: save the conversation to MongoDB
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Tailwind CSS, shadcn/ui (Radix), Vercel AI SDK UI (`@ai-sdk/react`), react-markdown |
| Backend | Node.js, Express 5, Mongoose, Vercel AI SDK (`ai`, `@ai-sdk/groq`), Zod, multer, unpdf, express-rate-limit |
| Database | MongoDB Atlas |
| Vector store | Pinecone (integrated embeddings, `llama-text-embed-v2`) |
| AI models | Groq `openai/gpt-oss-120b` (chat, structured output, agent), Groq `whisper-large-v3-turbo` (speech to text), browser Web Speech API (text to speech) |
| Auth | bcryptjs, jsonwebtoken |
| Deployment | Vercel (frontend), Render (API) |

---

## AI models, cost and token control

### Models chosen and why
- **`openai/gpt-oss-120b` on Groq**: an open model that is strong at tool calling and structured (JSON) output, which the agent, flashcards and quizzes depend on. Groq serves it very fast, and the free tier covers development and demos. **Why not a bigger model?** Answers are grounded in the user's own material, so the task is reading and summarising retrieved text rather than broad knowledge. A larger model would add cost and latency without improving grounded answers.
- **`whisper-large-v3-turbo` on Groq**: fast, accurate speech-to-text, included in Groq's free tier.
- **Pinecone `llama-text-embed-v2`**: embeddings are created inside Pinecone at upload and search time, so no separate embeddings provider or key is needed. Included in Pinecone's free Starter plan.
- **Browser text-to-speech**: free, and works offline once the answer is received.

### Approximate cost per user session
A typical session: 5 chat questions, 1 flashcard set, 1 quiz, 2 voice questions and 1 agent plan.

| Item | Approx. tokens |
|---|---|
| 5 chat answers | ~10,000 in / ~2,000 out |
| Flashcards + quiz | ~5,500 in / ~3,500 out |
| 2 voice answers | ~3,000 in / ~600 out |
| 1 agent plan (about 6 steps) | ~15,000 in / ~2,000 out |
| **Total** | **~34,000 in / ~8,000 out** |

At Groq's published `gpt-oss-120b` rates ($0.15 per million input tokens, $0.60 per million output tokens), that is about **$0.005 + $0.005 ≈ $0.01 per session**. Whisper adds about $0.0003 for 30 seconds of audio. Embeddings are free within Pinecone's monthly allowance.

- **Today:** £0. Everything runs on free tiers. The trade-off is rate limits and Render's cold starts.
- **At paid rates:** an active user doing 20 sessions a month would cost roughly **$0.20 per month**.

### Steps taken to control tokens
1. **Retrieval instead of whole documents**: only the top 5 chunks (top 10 for generation) are sent, never the full PDF.
2. **Relevance threshold (0.25)**: irrelevant chunks are dropped before they reach the model.
3. **Short memory**: chat sends the last 10 messages and the agent the last 12.
4. **Output caps** (`maxOutputTokens`): chat 1,000 · voice 600 · flashcards 2,500 · quiz 3,000 · agent 2,000.
5. **Low reasoning effort** for the reasoning model, and low temperature (0.2–0.3) for focused answers.
6. **Agent step limit** of 10, so a confused agent cannot loop forever.
7. **Voice recordings capped at 30 seconds.**
8. **Rate limiting**: 10 AI requests per minute per user on every AI endpoint (`429` beyond that).
9. **Embeddings computed once at upload**; each question only embeds the question itself.

---

## Security

- Passwords hashed with bcrypt; JWT signed with a secret stored only in environment variables
- **No API keys in the repo**: `.env` files are git-ignored, and the frontend only knows the public API URL
- Every database query and Pinecone search is filtered by the user id taken from the JWT, never from the request body
- Agent tools receive the user id from the server, so the model cannot act on another user's data
- Upload validation: PDF MIME type, 10 MB limit and a `%PDF` file-signature check. Audio uploads are also type- and size-checked
- Rate limiting on all AI endpoints; CORS restricted to the frontend URL
- Quiz answers are never sent to the browser before submission, and scoring happens on the server
- Prompts tell the model to treat document text as data, not instructions (prompt-injection defence)

---

## API overview

All routes except register, login and the public quiz routes require `Authorization: Bearer <token>`. AI routes are rate-limited.

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Create account / log in |
| GET | `/api/auth/me` | Current user (session restore) |
| GET / POST / DELETE | `/api/documents`, `/api/documents/:id` | Library, upload (multipart `file`), delete |
| POST | `/api/chat` | Streaming RAG chat |
| POST | `/api/chat/evaluate` | Groundedness score for an answer |
| GET / POST / DELETE | `/api/conversations`, `/api/conversations/:id` | Saved conversations |
| POST | `/api/flashcards/generate` | Generate a Zod-validated deck |
| GET / DELETE | `/api/flashcards`, `/api/flashcards/:id` | Decks |
| PATCH | `/api/flashcards/:id/cards/:cardId` | Review a card (Leitner box update) |
| POST | `/api/quizzes/generate` | Generate a Zod-validated quiz |
| GET / DELETE | `/api/quizzes`, `/api/quizzes/:id` | Quizzes (answers hidden) |
| POST / GET | `/api/quizzes/:id/attempts` | Submit answers (server scoring) / history |
| PATCH | `/api/quizzes/:id/share` | Turn the share link on or off |
| GET / POST | `/api/public/quizzes/:shareId`, `/api/public/quizzes/:shareId/check` | Public shared quiz (no login) |
| POST | `/api/voice/transcribe` | Whisper transcription (multipart `audio`) |
| POST | `/api/voice/answer` | Grounded spoken-style answer |
| GET / POST / PATCH / DELETE | `/api/tasks`, `/api/tasks/:id` | Study tasks |
| POST | `/api/agent` | Streaming study-plan agent with tool calls |

---

## Project structure

```
devmentor-m5/
├── client/                 React (Vite) frontend
│   └── src/
│       ├── api/            axios instance (adds the JWT)
│       ├── context/        AuthContext
│       ├── components/     ui (shadcn), documents, chat, voice, flashcards, quizzes, study, tasks, agent
│       └── pages/          Login, Register, Dashboard, ChatPage, FlashcardsPage, QuizPage, SharedQuizPage
└── server/                 Express API
    ├── ai/
    │   ├── prompts/        chat, voice, flashcard, quiz, agent and evaluator prompts
    │   ├── schemas/        Zod schemas (flashcards, quizzes, evaluation)
    │   └── tools/          agent tools
    ├── config/             MongoDB connection
    ├── controllers/  routes/  middleware/  models/
    ├── services/           pdf, chunking, Pinecone (vector), quiz, tasks
    └── scripts/            createIndex.js (one-time Pinecone setup)
```

---

## Running locally

**Requirements:** Node.js 22+, a MongoDB Atlas database, a Pinecone account and a Groq API key (all have free tiers).

### 1. Clone and install
```bash
git clone https://github.com/khushi898/devmentor-m5.git
cd devmentor-m5
cd server && npm install
cd ../client && npm install
```

### 2. Environment variables

`server/.env`
```
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=a_long_random_string
CLIENT_URL=http://localhost:5173
GROQ_API_KEY=your_groq_key
GROQ_MODEL=openai/gpt-oss-120b
PINECONE_API_KEY=your_pinecone_key
PINECONE_INDEX=devmentor
```

`client/.env`
```
VITE_API_URL=http://localhost:5000/api
```

### 3. Create the Pinecone index (once)
```bash
cd server
node scripts/createIndex.js
```

### 4. Start both apps
```bash
# terminal 1
cd server && npm run dev

# terminal 2
cd client && npm run dev
```
Open http://localhost:5173.

### Deployment
- **API (Render):** root directory `server`, build `npm install`, start `npm start`, with the same variables as `server/.env` (no `PORT`) and `CLIENT_URL` set to the Vercel URL.
- **Frontend (Vercel):** root directory `client`, framework Vite, `VITE_API_URL` set to the Render URL plus `/api`. `vercel.json` rewrites all routes to `index.html` for React Router.

---

## Known limitations
- Scanned (image-only) PDFs are rejected because they contain no extractable text.
- Render's free tier sleeps when idle, so the first request can take up to about 50 seconds.
- Free-tier rate limits on Groq can briefly slow heavy use; the app shows a clear message when a limit is hit.
- Whisper occasionally adds a stray word during silence; the transcript is always shown so the user can see what was understood.