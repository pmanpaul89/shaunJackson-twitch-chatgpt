# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A minimal Node.js/Express API that acts as a Twitch (or Nightbot/StreamElements) chatbot command backend, forwarding viewer messages to OpenAI's API and returning a chat-safe response. The entire server lives in a single file: `index.js`.

## Commands

- Install dependencies: `npm install`
- Run the server: `npm start` (runs `node index.js`, listens on `process.env.PORT || 3000`)
- No lint, test, or build scripts are defined in `package.json` — there is no test suite in this repo.

## Configuration

The app is configured entirely via environment variables (no `.env` loading is wired up in code, so set these in the shell or the deployment platform):

- `OPENAI_API_KEY` — OpenAI secret key, required.
- `GPT_MODE` — either `"CHAT"` or `"PROMPT"` (see Architecture below). Any other value falls through to PROMPT-mode branches.
- `HISTORY_LENGTH` — only used in `CHAT` mode; number of user/agent message pairs kept in memory before the oldest pair is pruned.
- `PORT` — optional, defaults to `3000`.

`file_context.txt` in the repo root supplies the persona/background text sent to OpenAI. In `CHAT` mode it becomes the `system` message content; in `PROMPT` mode it is prepended to every prompt. This file is read once, asynchronously, at process startup.

## Architecture

Everything happens in `index.js`, gated by the `GPT_MODE` env var:

- **`CHAT` mode**: maintains an in-memory `messages` array (OpenAI chat-completions format) shared across *all* callers for the lifetime of the process — there is no per-user session isolation beyond what's encoded in the text of the message itself. Callers are expected to prefix their message with `username:` (see the route below) so the model can distinguish speakers within the shared history. When `messages.length` exceeds `HISTORY_LENGTH * 2 + 1`, the oldest user/assistant pair is spliced out. Uses model `gpt-3.5-turbo` via `openai.createChatCompletion`.
- **`PROMPT` mode**: stateless — builds a one-off prompt as `file_context + "\n\nQ:" + text + "\nA:"` and calls `openai.createCompletion` with model `text-davinci-003`. No history is kept.

Routes:
- `GET /` — health check / catch-all, always responds `Yo!`.
- `GET /gpt/:text` — the main endpoint. `:text` is expected to be `${username}:${message}` (this convention comes from the Nightbot/StreamElements command templates in the README, which urlfetch this route). Both modes truncate the model's response to 399 characters to respect Twitch chat's message length limit before sending it back as plain text.

Note: `const { Configuration, OpenAIApi } = require("openai")` and the OpenAI client are instantiated fresh on every request inside the `/gpt/:text` handler, rather than once at startup.

## Deployment

Designed to be deployed on Cyclic (see README for the click-to-deploy flow). The three env vars above (`GPT_MODE`, `HISTORY_LENGTH`, `OPENAI_API_KEY`) are set in the Cyclic dashboard. The deployed URL is then wired into a StreamElements or Nightbot custom command that calls `/gpt/:text` with the viewer's username and message.
