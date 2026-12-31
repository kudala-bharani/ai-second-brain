# AI Second Brain

**A personal notebook you can edit through chat.** Ask a question, open the note behind the answer and correct an outdated detail without leaving the conversation.

[**Open the live app**](https://ai-second-brain-beige.vercel.app/) · [Try a chat update](#try-a-chat-update) · [How it works](#how-it-works) · [Run locally](#run-locally)

![Asking a question in chat and inspecting the notebook entry behind the answer](docs/preview.webp)

[View the expanded source note](docs/screenshot.webp) · [Read the build notes](https://bharani-kudala.me/projects/ai-second-brain/)

## Try a chat update

Sign in with email and password. In a fresh notebook, choose **Add memory** and save this sample as one note.

```text
Contact details
Phone: 202-555-0164.
Call after 5 pm.
```

| Send in chat | What to check |
| --- | --- |
| `What is my phone number?` | Expand the citation and open the note containing `202-555-0164`. |
| `Change my phone number` | Chat asks for the replacement. The note still has the original number. |
| `202-555-0102` | Select **Open memory** under **Memory updated**. The number changed and “Call after 5 pm.” is intact. |

Start a **New chat** and ask for the number again. You should get `202-555-0102` from the saved note. This example also works with **Auto-save facts** off. Turn it on to let chat save supported facts you share without an explicit request.

You can also edit or delete notes directly, search titles and text, and filter by tag. **History** shows the latest ten saved answers and their sources. **Ask again** runs a read-only query, so replaying an old update leaves your notebook alone.

## How it works

A [Next.js route](src/app/api/query/route.ts) authenticates the request with Supabase. The [chat handler](src/lib/chat-turn.ts) can process a correction and a separate question in one message.

```mermaid
flowchart TD
    Chat["Signed-in chat"] --> Route["Next.js chat handler"]
    Route -->|Question| Search["Vector or keyword search"]
    Search --> Evidence["Verify excerpts"]
    Route -->|Phone or email| Contact["Look up a labeled value"]
    Route -->|Save or edit| Write["Verify database write"]
    Evidence --> Reply["Cited answer or edit confirmation"]
    Contact --> Reply
    Write --> Reply
    Reply --> History["Supabase history"]
```

### Can I trust the quotation?

[The retrieval code](src/lib/notebook-answer.ts) asks an OpenRouter model to select exact excerpts. The server checks each quote against the cited title or text. That verifies the wording. You can open the source to judge whether it answers your question. If the model is unavailable or returns an invalid quote, the app shows matching note previews. Supported phone and email lookups can skip the model entirely.

[ONNX Runtime](src/lib/embeddings.ts) runs the [bundled BGE model](src/models/bge-small-en-v1.5) on the server. It encodes up to 512 tokens per note as a single 384-dimensional vector for pgvector cosine search. Short notes work best. Keyword search can still find notes saved without an embedding during an outage.

### What if the note changes while chat waits?

A [pending contact correction](src/lib/chat-memory.ts) keeps a copy of the original note in account history. When the new value arrives, the [database update](src/lib/memory-store.ts) requires the same owner, note ID, title and text. If you edited the text in another tab, the stale reply cannot overwrite it. A simultaneous tag edit survives because chat leaves tags alone. The app shows **Memory updated** only after the database returns the changed row.

### Where does my data go?

Supabase stores notes, questions, answers and copies of cited sources. [Row-level security](supabase/schema.sql) scopes notes and history to the signed-in account. The active conversation lives in the browser. Model-backed requests may send your message, previous question, note titles and relevant excerpts to OpenRouter.

The web interface uses Next.js 14, React 18, TypeScript and Tailwind CSS. Vercel hosts the live app.

## Run locally

Use Node.js 24, npm and a Supabase project. Add an OpenRouter key to enable model-backed answers and intent detection.

### 1. Install dependencies

```bash
git clone https://github.com/kudala-bharani/ai-second-brain.git
cd ai-second-brain
npm ci
cp .env.local.example .env.local
```

### 2. Set up Supabase

In a fresh project's SQL Editor, run [`supabase/schema.sql`](supabase/schema.sql) once. It creates the notes, history, ownership policies, and vector search function. [`migration_feature_upgrade.sql`](supabase/migration_feature_upgrade.sql) is for older databases that lack those features.

Give authenticated sessions the table access that the app needs for the Data API. Keep the ownership policies in place. See [Supabase Data API grants](https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically) for background.

```sql
grant select, insert, update, delete on table public.memories to authenticated;
grant select, insert on table public.query_history to authenticated;
```

If email confirmation is enabled, add `http://localhost:3000/auth/callback` to the Supabase redirect allowlist. For a hosted deployment, set **Site URL** to your public origin and add its exact `/auth/callback` URL as well. Keep the default confirmation email template. [Supabase redirect settings](https://supabase.com/docs/guides/auth/redirect-urls)

### 3. Configure the app

Replace the placeholders from [the example file](.env.local.example) in `.env.local`. Keep the OpenRouter key on the server.

| Variable | Value |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | The project's public API key, either publishable or legacy anon |
| `OPENROUTER_API_KEY` | Your [OpenRouter key](https://openrouter.ai/keys) for model-backed features |
| `OPENROUTER_MODELS` | Optional comma-separated model IDs that support structured output. Defaults to `openrouter/free`. |
| `NEXT_PUBLIC_APP_URL` | Optional app origin used for OpenRouter request attribution. Defaults to `http://localhost:3000`. |

### 4. Start the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). For Vercel, set the same environment variables in the project and use the deployment origin for `NEXT_PUBLIC_APP_URL`.

## Tests

After `npm ci`, run the [chat regression suite](tests/chat-memory.test.cjs) without a live account or API key.

```sh
npm test
```

The suite uses synthetic notes and mocks the database, embeddings and model calls. It checks the phone correction above, retries, simultaneous edits, read-only history, provider outages and false save confirmations.

Run `npm run build` for a production build. With the app running, [check the embedding endpoint](http://localhost:3000/api/test-embedding). A successful response includes `"ok": true` and `"dimensions": 384`.

<details>
<summary><strong>API routes</strong></summary>

| Route | Purpose |
| --- | --- |
| `GET /api/memories` | List signed-in user's notes |
| `POST /api/memories` | Add a note |
| `PATCH /api/memories/:id` | Edit a note and refresh its embedding |
| `DELETE /api/memories/:id` | Delete a note |
| `POST /api/query` | Ask a question or request a notebook change |
| `GET /api/query-history` | Retrieve recent saved answers |
| `GET /api/test-embedding` | Check local embedding health |

</details>

## License

MIT. The bundled [BGE model](src/models/bge-small-en-v1.5/LICENSE.txt), [Geist](src/app/fonts/Geist-OFL.txt) and [Newsreader](src/app/fonts/Newsreader-OFL.txt) include their own licenses.
