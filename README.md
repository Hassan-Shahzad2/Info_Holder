# University Counselor

An AI admission counselor that answers from a university's own documents. Ask about fees, eligibility or a syllabus and it searches the official PDFs before it replies. Ask for the details by email and it sends them.

**[Case study](https://hassanshahzad.site/work/production-rag)** · **[The n8n workflow](n8n/university-counselor.json)**

## How it works

**1. Load the documents.** Run this once, and again whenever the PDFs change.

```mermaid
flowchart LR
  A[Google Drive<br>find the PDFs] --> B[Download] --> C[Extract text] --> D[(Pinecone)]
  E[OpenAI<br>embeddings] -.-> D
```

**2. Answer a question.** This runs for every message.

```mermaid
flowchart LR
  W[Webhook<br>student asks] --> A[AI Agent]
  M[OpenAI<br>gpt-4o-mini] -.-> A
  H[Memory<br>per session] -.-> A
  P[(Pinecone<br>search tool)] -.-> A
  A --> S[Supabase<br>save the answer] --> Q{Email<br>requested?}
  Q -- yes --> G[Gmail<br>send details] --> R[Reply in chat]
  Q -- no --> R
```

- **The agent decides when to search.** Pinecone is attached as a tool, described so the model knows what it can find there.
- **It remembers the conversation.** Memory is kept per session, so follow-up questions work.
- **Email only when asked.** The agent adds a marker to its answer when a student asks for an email, and a Switch node routes on it.

## Run it

1. In n8n, choose **Import from file** and pick [`n8n/university-counselor.json`](n8n/university-counselor.json).
2. Connect your own OpenAI, Pinecone, Supabase, Google Drive and Gmail credentials.
3. Replace `CHANGE-ME` with your webhook path and `YOUR-DRIVE-FOLDER-ID` with your folder of PDFs.
4. Create a Pinecone index called `university-admission-rag` and a Supabase table called `chat_history`.
5. Run the loading part once, then set `WEBHOOK_URL` in `index.html` to your webhook and open the page.

**Before you put it online:** the page calls the webhook straight from the browser, so anyone could use it. Place a small server in front that checks a CAPTCHA, limits requests and holds the webhook key.

The workflow is a cleaned copy: credentials, folder links and IDs have been removed.
