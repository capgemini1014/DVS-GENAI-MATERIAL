# Travel Chat Assistant

The Chainlit UI stores chat threads and messages in PostgreSQL. Each authenticated
Chainlit thread uses its own ID as the LangGraph `thread_id`, so resuming a chat
restores its travel workflow while a new chat starts with isolated state.

## Configuration

Set the following environment variables. PostgreSQL is recommended for
deployments; SQLite is also supported for a single-process local preview:

```bash
OPENAI_API_KEY=
LLM_MODEL=gpt-4o-mini
LLM_AGENT_URL=http://localhost:8000/chat
CHAINLIT_DATABASE_URL=sqlite+aiosqlite:////tmp/travel-chat-preview.db
CHAINLIT_AUTH_SECRET=
CHAINLIT_USERS_JSON={}
```

For PostgreSQL, use a `postgresql+asyncpg://` URL instead and apply the schema
with `psql` as shown below.

`CHAINLIT_USERS_JSON` maps lowercase usernames to PBKDF2-SHA256 password hashes.
Generate a hash for each user with:

```python
import hashlib
import secrets

salt = secrets.token_bytes(16)
password = "replace-with-the-user-password"
digest = hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 310_000)
print(f"pbkdf2_sha256$310000${salt.hex()}${digest.hex()}")
```

Set the resulting hash in the secret, for example:

```json
{"traveler@example.com":"pbkdf2_sha256$310000$SALT_HEX$HASH_HEX"}
```

Generate a stable signing secret for Chainlit authentication (for example with
`openssl rand -hex 32`). Do not use the example placeholder values in a deployed
environment.

## Database setup

Apply the Chainlit data-layer schema once to the database configured by
`CHAINLIT_DATABASE_URL`. The schema is in `sql/chainlit_schema.sql`. For SQLite:

```bash
python3 -c 'import sqlite3; sqlite3.connect("/tmp/travel-chat-preview.db").executescript(open("sql/chainlit_schema.sql").read())'
```

For PostgreSQL:

```bash
psql "postgresql://user:password@localhost:5432/travel_chat" \
  -f sql/chainlit_schema.sql
```

The database user needs permission to read and write these tables. Chainlit
associates stored threads with the authenticated user and exposes them in its
chat history UI.

For EKS deployments, configure these GitHub Actions repository secrets:
`CHAINLIT_DATABASE_URL` (PostgreSQL URL using `postgresql+asyncpg://`),
`CHAINLIT_AUTH_SECRET` (long random secret), and `CHAINLIT_USERS_JSON` (the
username-to-password-hash JSON object described above). The deploy workflow
uses them to populate the `travel-agent-secrets` Kubernetes Secret.

The LangGraph backend separately persists travel workflow state. For state to
survive backend restarts, configure the backend with
`CHECKPOINTER_TYPE=postgres` and `LANGGRAPH_POSTGRES_URI` pointing at a
PostgreSQL database. The chat transcript database does not replace the
LangGraph checkpointer.

## Run locally

```bash
pip install -r requirements.txt
chainlit run app.py --host 0.0.0.0 --port 8000
```

The `/chat` backend API requires a `thread_id`. The UI uses the active Chainlit
thread ID for `start`, `save_draft`, and subsequent travel actions; the same ID
is restored when a user reopens that thread.
