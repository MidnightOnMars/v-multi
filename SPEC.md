# V-MULTI: Word Counter Service

## Purpose

Validation target for multi-backend coordination. Two agentic backends
cooperate in a single pipeline: GPT-OSS (via Cline) builds a Python Flask
API, then Claude Code builds a TypeScript CLI client that consumes it.
The goal is proving factory coordination, not building a real product.

## Project Structure

```
server/                  # Python Flask API (built by GPT-OSS via Cline)
  app.py                 # Flask application with API endpoints
  tests/
    test_app.py          # Pytest unit tests for counting logic and API

client/                  # TypeScript CLI client (built by Claude Code)
  src/
    index.ts             # CLI entry point: reads text, calls API, prints results
  tests/
    client.test.ts       # Jest tests (mock HTTP, test formatting)
  tsconfig.json
  package.json
  jest.config.ts

test-integration.sh      # Integration test script (built by Claude Code)
```

## Component 1: Python Flask API (server/)

### Endpoints

**GET /api/health**
- Returns: `{"status": "ok"}`
- Status code: 200

**POST /api/count**
- Request body: `{"text": "<string>"}`
- Returns:
  ```json
  {
    "words": <int>,
    "characters": <int>,
    "characters_no_spaces": <int>,
    "lines": <int>,
    "sentences": <int>
  }
  ```
- Status code: 200
- Error: 400 if `text` field is missing or not a string

### Counting Rules

- **words**: Split on whitespace. Empty string has 0 words.
- **characters**: Total characters including whitespace and newlines.
- **characters_no_spaces**: Characters excluding all whitespace.
- **lines**: Number of lines (split on `\n`). Empty string has 0 lines.
  Single line with no newline has 1 line.
- **sentences**: Count of `.`, `!`, and `?` characters. "Hello. World!"
  has 2 sentences. Empty string has 0.

### Unit Tests (pytest)

Test cases must include:
- Empty string (all counts are 0)
- Single word ("hello": 1 word, 5 chars, 5 chars_no_spaces, 1 line, 0 sentences)
- Multiple words with punctuation
- Multi-line text (verify line count)
- Sentence counting with mixed punctuation
- Missing text field returns 400
- Non-string text field returns 400
- Health endpoint returns ok

### Requirements

- Flask (no other web framework)
- No database, no persistence
- All counting logic in pure functions (testable without Flask)
- app.py must be runnable with: `flask run --port 5555`

## Component 2: TypeScript CLI Client (client/)

### Behavior

The client reads text from stdin, sends it to the API, and prints
formatted results to stdout.

```
Usage: cat file.txt | npx ts-node src/index.ts <server-url>
       echo "Hello world" | npx ts-node src/index.ts http://localhost:5555
```

**Output format** (one line per metric, human-readable):
```
Words:                5
Characters:          27
Characters (no spaces): 22
Lines:                2
Sentences:            1
```

Right-aligned numbers, fixed-width labels. Exit code 0 on success,
1 on any error (connection refused, bad response, missing argument).

### Error Handling

- No server URL argument: print usage message to stderr, exit 1
- Empty stdin: send empty string to API (valid, returns all zeros)
- Connection refused: print "Error: cannot connect to <url>" to stderr, exit 1
- Non-200 response: print "Error: server returned <status>" to stderr, exit 1

### Unit Tests (Jest with ts-jest)

Mock the HTTP call (do not require a running server). Test:
- Output formatting with known API response
- Error handling for missing argument
- Error handling for failed HTTP call

### Requirements

- TypeScript with strict mode
- Node.js built-in `http` or `https` module for the HTTP call (no axios, no node-fetch)
- ts-jest for testing
- tsconfig.json with strict: true, target: ES2020, module: commonjs

## Component 3: Integration Test (test-integration.sh)

A shell script that:
1. Starts the Flask server in background on port 5555
2. Waits for the health endpoint to respond (max 15 seconds)
3. Pipes known text to the TypeScript client pointing at the server
4. Verifies the output contains expected counts
5. Kills the server (via trap, so cleanup happens even on failure)
6. Exits 0 on success, 1 on any failure

**Test input:** "Hello world.\nThis is a test."
**Expected output must contain:** words: 6, lines: 2, sentences: 2

The integration test proves both components work together end-to-end.

## API Contract (for cross-component handoff)

This is the contract that the client must implement against:

```
POST http://<server>/api/count
Content-Type: application/json

{"text": "the text to count"}

Response 200:
{"words": N, "characters": N, "characters_no_spaces": N, "lines": N, "sentences": N}

GET http://<server>/api/health
Response 200:
{"status": "ok"}
```

The client receives the server URL as its first command-line argument.
