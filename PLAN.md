# Pickleball Coach: plan

A pickleball coach you can ask about technique and strategy. It answers from what
instructional YouTube coaches say in their videos, and it links each claim to the moment
in the video that supports it.

This repository owns the whole RAG pipeline and all LLM work. It reads transcripts from
[youtube-summarizer](https://github.com/connoryoung7/youtube-summarizer) over that
service's HTTP API. Conversations with the coach happen through this repository's own HTTP
API.

*Planned 2026-12-19. Nothing here is built yet.*

## Decisions

| Area | Decision | Why |
|---|---|---|
| Product | Q&A about technique and strategy. Every answer cites `youtube.com/watch?v=…&t=Ns` links. Personalized coaching (drills, memory across conversations) comes later; game analysis is out of scope. | Pickleball teaching is visual. Sending you to the exact moment is worth more than a paraphrase. |
| Users | One user, an advanced player. The player's level is fixed in config. There's no auth, and everything is published on localhost only. | It's a personal tool. |
| Data source | `GET /v1/transcripts` on youtube-summarizer, polled with a cursor. There is no shared database. | The contract is explicit and versioned (`openapi.json` in that repository), so youtube-summarizer can change its schema freely. A cursor reset to the start rebuilds everything through the same code path. |
| LLM work | All of it lives here. youtube-summarizer stays domain-agnostic. | What counts as relevant is specific to the coach, and the prompts get revised alongside the index they feed. |
| What gets indexed | Structured **coaching points** extracted by an LLM. Each one carries its verbatim excerpt and timestamps. | Raw caption chunks retrieve badly. Extraction is also the filter: sponsor reads and banter produce no points. The excerpt makes made-up advice detectable. |
| Skill level | `beginner`, `intermediate`, `advanced` or `all`. A specific level is set only when the video says so explicitly. It **boosts** ranking and never filters. | Labels inferred from vague cues are guesses. A filter would silently hide the best match for a question. |
| Models | `claude-opus-5-5` for both extraction and the coach. | It's a capable default. Once the eval exists, cheaper settings can be measured against it. |
| Agent | Our own loop, using the Anthropic SDK's tool runner, with one tool: `search_coaching_points`. | Owning the loop is what makes the coach testable end to end with the eval. |
| Search | Hybrid: pgvector similarity plus Postgres full-text, merged with reciprocal rank fusion, then the skill-level boost. Embeddings come from a local open-source model. | Full-text catches jargon (Erne, ATP, stacking); vectors catch paraphrase. At a few thousand rows, Postgres is all the vector store this needs. |
| Source policy | Cited claims link to timestamps. The model's own knowledge is allowed but labeled *(not from your sources)*. When coaches disagree, both are named. Rules answers give the source's date and point to the current rulebook. | A coach limited to its sources would be useless wherever the channels have gaps. Without labels, the citations would be decorative. |
| Index changes | Builds are **versioned**, keyed by a hash of the prompt, schema, model and embedding model. An `active` build serves questions. A new build is made alongside it and activated only when it passes the eval. | Prompt experiments never put the coach you're using at risk, and every change can be compared before and after. |
| Storage | A dedicated Postgres on `pgvector/pgvector:pg17`, in this repository's own compose file. | The two services fail and get backed up independently. |
| Interface | A FastAPI conversation API. A CLI is used for building and debugging. A web UI over the tailnet comes later. | Any client can sit on top of the API. |

## How it fits together

```mermaid
flowchart LR
    subgraph ys[youtube-summarizer]
        T[GET /v1/transcripts]
        C[POST /v1/channels]
    end
    subgraph pc[pickleball-coach]
        S[sync: poll cursor] --> R[(transcripts)]
        R --> X[extract: Claude Opus 5.5] --> P[(coaching_points<br/>per build)]
        P --> E[embed + full-text index]
        E --> Q[search_coaching_points]
        Q --> A[coach agent: tool runner]
        A --> API[conversation API]
    end
    T --> S
    API --> U[you: CLI / web later]
    U -. optional: add a channel .-> C
```

## Contract with youtube-summarizer

- **`GET /v1/transcripts?after=<cursor>&limit=N`**
  - Returns transcripts in the order they were saved, each with its video and channel metadata and its timed `segments`.
  - Store `next_cursor` and poll with it. Keep requesting while `has_more` is true.
  - A video can come back when its transcript is re-fetched, for example when creator captions replace auto captions. **Replace what you hold for that video; never append to it.**
  - Transcripts are served about a minute after they're saved, so nothing is skipped and there's no overlap window to handle on this side.
- **`POST /v1/channels`** (in progress on youtube-summarizer's `add-channels-endpoint` branch) tracks a channel for that service to sync.
  - The coach can use it for a `coach channels add @handle` command.
  - This reverses an earlier decision that the YouTube service never takes instructions from this side. Adding a channel spends YouTube Data API quota and proxy data.
- **Base URL:** `YOUTUBE_SUMMARIZER_URL`. It defaults to `http://localhost:8000` on the host and `http://youtube-summarizer-api:8000` inside compose, over the external `youtube-summarizer-api` network.
- **The contract is youtube-summarizer's `openapi.json`.** The client here is tested against fixtures in that shape. When `/v2` appears, it gets its own adapter.

The source sits behind a protocol, the same way `TranscriptionProvider` works in youtube-summarizer:

```python
class TranscriptSource(Protocol):
    def fetch_since(self, cursor: str | None, limit: int) -> TranscriptPage: ...
```

The HTTP client implements it, and tests use a fake.

## The coaching point

Extraction returns this schema. Structured outputs enforce it, and a Pydantic model validates it:

| Field | Set by | Notes |
|---|---|---|
| `topic` | LLM | Fixed list: serve, return, third-shot drop, third-shot drive, dink, reset, speed-up, counter, lob, overhead, Erne, ATP, volley, transition zone, stacking, positioning, partner communication, strategy, mental game, footwork, `other` |
| `suggested_topic` | LLM | Only with `other`. Topics that keep being suggested get promoted to the list. |
| `situation` | LLM | When the advice applies, e.g. "serving team, opponents at the kitchen". |
| `advice` | LLM | Standalone, with terminology corrected ("drink shot" → dink). This is what gets embedded. |
| `excerpt` | LLM | The verbatim transcript span the advice comes from. |
| `start_s`, `end_s` | LLM | Must line up with segment start times. The transcript is shown to the model as `[312.4] text` lines. |
| `needs_visual` | LLM | The span points at something on screen ("watch my paddle here"). The coach sends you to the clip rather than paraphrasing it. |
| `skill_level` | LLM | `beginner`, `intermediate`, `advanced` or `all`. A specific level only when the video gives an explicit signal. |
| `coach` | code | The channel name. Guest appearances are credited to the host: captions have no speaker labels. |
| `published_at`, `youtube_video_id` | code | From the transcript record. |

**Checks run in code before a point is stored:**

- The excerpt, normalized for case, punctuation and whitespace, must appear in the transcript between `start_s` and `end_s`, give or take a couple of segments.
- `start_s` must snap to a real segment start.
- `topic` must be on the list.

A point that fails is logged and dropped. The failure rate per build is an eval metric.

## Data model

| Table | Holds |
|---|---|
| `sync_state` | The youtube-summarizer cursor and when the last sync ran. |
| `transcripts` | One row per video: metadata, `segments`, `fetched_at`. Replaced whole when a video is re-served. |
| `builds` | `version` (the config hash), model, effort, prompt and schema hashes, embedding model, `status` (`building`, `ready`, `active` or `retired`), `metrics` JSON, `activated_at`. A partial unique index allows only one `active` build. |
| `extractions` | `(build_id, youtube_video_id)` → the raw LLM output plus the `fetched_at` it was extracted from. Stored so re-embedding and re-ranking never call the LLM again. A mismatched `fetched_at` means the transcript changed and the video needs re-extracting. |
| `coaching_points` | The fields above, plus `build_id`, `embedding vector(N)` and a generated `tsvector` over the topic, situation, advice and excerpt. |
| `conversations` | `id`, `title`, `created_at`. |
| `messages` | `conversation_id`, `seq`, `role`, `content` (the full API content blocks, JSON), `citations`. **Append-only.** |

`messages.content` keeps exactly what the API returned: thinking, `tool_use` and `tool_result` blocks included. Claude Opus 5.5 checks that the history replayed to it hasn't been edited, so history is replayed unchanged and never rewritten.

## Pipeline

### Sync (incremental)

`coach sync` does three things:

1. Pulls pages from the cursor until `has_more` is false and upserts `transcripts`.
2. For every `active` or `building` build, extracts each new or changed video with the regular Messages API, then embeds the resulting points.
3. Saves the cursor.

A few videos per run cost cents, and new points are searchable within minutes. A `scheduler` container runs it every 15 minutes. That's a sleep loop around the CLI command, with no Celery or Redis: one small job doesn't need a queue.

### Rebuild (new extractor version)

1. `coach builds create` hashes the current configuration and creates a `building` row.
2. `coach builds extract <version>` sends every transcript through the **Message Batches API**, at half price. Results arrive within hours and are checked, stored and embedded.
3. `coach eval all --build <version>` writes `metrics`.
4. `coach builds activate <version>` refuses unless the gate below passes. `--force` exists only for the very first build, before the golden set exists.

Extraction requests set `model="claude-opus-5-5"` and an explicit `output_config.effort`. Start at `medium` and measure lower settings against the eval. Every response's `stop_reason` is checked before it's read. Regular requests enable server-side refusal fallbacks; the Batches API doesn't accept that parameter, so a refused batch item gets retried individually.

### Search

`search_coaching_points(query, topic=None, coach=None, limit=8)`:

1. Searches the active build only.
2. Takes the top 50 by vector similarity and the top 50 by full-text rank (`websearch_to_tsquery`), with `topic` and `coach` applied as filters when the agent sets them.
3. Merges the two lists with reciprocal rank fusion.
4. Applies the skill boost for an advanced player: a large one for `advanced`, a small one for `intermediate`, none for `all`, and a penalty for `beginner`.
5. Returns each point with a short id (`p123`), the advice, situation, excerpt, coach, `published_at`, `needs_visual` and the `&t=` link.

`coach search "query"` prints the same results, for debugging.

### Coach agent

- **Loop:** the Anthropic SDK tool runner (`client.beta.messages.tool_runner` with an `@beta_tool` search function) on `claude-opus-5-5`. Thinking is always on with this model; depth is set with `output_config.effort`.
- **System prompt:** the coach's persona for an advanced player (it assumes the fundamentals) and the source policy:
  - Cite points inline as `[p123]`.
  - Label anything from the model's own knowledge *(not from your sources)*.
  - Name each coach when they disagree, and say which position fits your situation.
  - Date rules answers and point to the rulebook.
  - For `needs_visual` points, send you to the clip.
  - Search more than once when a question has several parts.
- **Citations:** the API turns `[p123]` markers into citation objects: video title, coach, link, excerpt. A marker for a point that no search in that turn returned is removed and logged. The answer eval counts these.
- **Caching:** the system prompt and tool definitions come first in each request and are cached.
- **Refusals:** `stop_reason` is checked, and server-side refusal fallbacks are enabled.

### Conversation API

FastAPI, published on `127.0.0.1:8001`, with no auth:

| Endpoint | Does |
|---|---|
| `POST /v1/conversations` | Starts a conversation and returns its id. |
| `POST /v1/conversations/{id}/messages` | Sends a question and returns the coach's answer: `text` plus `citations`. With `Accept: text/event-stream`, the answer streams. |
| `GET /v1/conversations/{id}` | The conversation so far, with citations. |
| `GET /v1/conversations` | Recent conversations. |

Like youtube-summarizer, the response models are snapshotted to `openapi.json` and a test fails when they drift.

## Evaluation

| What | How | Runs |
|---|---|---|
| Golden set | `eval/golden.yaml`: 20–30 real questions from your own game, each with 1–3 videos (and timestamps, where known) that should come up. **Written by you**, and needed before the activation gate can work. | n/a |
| Extraction checks | The rate of points failing the code checks above. | Every build |
| Faithfulness | Claude Opus 5.5 judges whether each excerpt supports its advice, run as a batch. Gives an unsupported rate. | Every build |
| Retrieval | recall@10 against the golden set's videos. No LLM; it takes seconds. | Every build, and every ranking change |
| Answers | Code checks that citations are valid and that timestamps exist in the retrieved points. An LLM grades the source policy against a short rubric. You also read a handful. | Before activating, and after prompt changes |

**The activation gate:**

- recall@10 is at least the active build's;
- the unsupported rate is at or below a threshold (start at 2%);
- the code-check failure rate is at or below 5%;
- the answer checks pass.

## Repository layout

```
pickleball-coach/
├── pyproject.toml          # uv, ruff, ty, pytest: same toolchain as youtube-summarizer
├── docker-compose.yml      # postgres (pgvector, 127.0.0.1:5433), api (127.0.0.1:8001), scheduler
├── openapi.json            # snapshot of this repo's own API contract
├── eval/golden.yaml
├── src/pickleball_coach/
│   ├── config.py           # pydantic-settings
│   ├── db.py, schema.sql   # idempotent schema, like youtube-summarizer's init-db
│   ├── sources/            # TranscriptSource protocol + the youtube-summarizer HTTP client
│   ├── extraction/         # schema, prompt, extractor (Messages API + Batches), checks
│   ├── index/              # embeddings, full-text, search + fusion + boost
│   ├── builds.py           # versions, status, activation gate
│   ├── coach/              # system prompt, tool runner loop, citation mapping
│   ├── evals/              # retrieval, faithfulness, answers
│   ├── api.py              # FastAPI conversation API
│   └── main.py             # CLI: sync, builds, search, ask, eval, channels
└── tests/
```

Postgres goes on host port 5433, because another project already uses 5432 on this machine. The compose file declares `youtube-summarizer-api` as an external network, so youtube-summarizer's stack must be up first, since that's what creates the network.

## Configuration

| Variable | Default |
|---|---|
| `DATABASE_URL` | `postgresql://postgres:postgres@localhost:5433/coach` |
| `YOUTUBE_SUMMARIZER_URL` | `http://localhost:8000` |
| `ANTHROPIC_API_KEY` | Required in containers. On the host, `ant auth login` works instead. |
| `CLAUDE_MODEL` | `claude-opus-5-5` |
| `EXTRACTION_EFFORT`, `COACH_EFFORT` | `medium` |
| `EMBEDDING_MODEL` | To be decided (see open questions) |
| `PLAYER_LEVEL` | `advanced` |
| `SYNC_INTERVAL_MINUTES` | `15` |

## Milestones

Each milestone ends with something that runs and has tests.

1. **Skeleton.**
   - The repository, toolchain, compose file with pgvector Postgres, schema and config.
   - `coach init-db` works.
2. **Ingestion.**
   - `TranscriptSource`, the HTTP client and `coach sync` (transcripts only).
   - Tests with a fake source, plus fixtures shaped like youtube-summarizer's `openapi.json`.
   - Run it against the real service and check the counts against `youtube-summarizer status`.
3. **Extraction v1.**
   - The schema, the prompt and the code checks.
   - Run on about 10 hand-picked videos and read every point. Iterate the prompt until the points look like coaching.
   - Store raw outputs; add the `builds` table.
4. **Golden set (you, in parallel with 3–4).** 20–30 questions with the videos that should come up.
5. **Index and search.**
   - Embeddings, full-text, fusion and the boost.
   - `coach search`, plus the recall@10 eval.
   - Pick the embedding model by recall@10.
6. **First full build.**
   - Batch extraction over the whole corpus, then the faithfulness eval.
   - Activate it, with `--force` if the golden set isn't ready.
   - The first real cost measurement.
7. **The coach.**
   - The tool runner loop, the system prompt and citation mapping.
   - `coach ask "…"` in the terminal, plus the answer eval.
8. **Conversation API.**
   - The endpoints, `messages` storage, streaming and the `openapi.json` snapshot.
9. **Scheduler.**
   - Incremental sync and extraction every 15 minutes in compose.
   - A rebuild while new videos arrive covers them in both builds.

**Later:** a web UI over the tailnet (if you'll use it from your phone at the courts), `coach channels add` through `POST /v1/channels`, and personalized coaching that remembers your weaknesses across conversations.

## Estimated costs

These are estimates for about 300 long-form videos plus shorts. Measure the real counts in milestone 2.

- **A full extraction build:** roughly $10–15 at batch rates on Claude Opus 5.5, plus a few dollars for the faithfulness batch.
- **Incremental extraction:** cents per sync.
- **A question to the coach:** around $0.10, with about 15k input and 1.5k output tokens.

## Open questions

- **Embedding model:** choose by recall@10 on the golden set. Prefer one that runs well on CPU; ONNX-based libraries keep the Docker image smaller than a full PyTorch install.
- **Shorts:** included by default, since they're often one dense tip. Check whether their points hold up in milestone 3.
- **Topic list:** refine it from the `suggested_topic` values.
- **Faithfulness threshold:** 2% is a starting guess. Set it after reading the first build's failures.
- **Desk or phone:** this decides whether the web UI moves up.
- **Channel management:** whether `coach channels add` should exist, given that it spends the YouTube service's quota.
