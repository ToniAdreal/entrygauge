# EntryGauge

EntryGauge is a read-only submission preflight for agent builders. It separates mechanical checks from decisions that require real evidence and human approval. Its first event profile covers Agent Stack 48, Track 02.

## Run the browser demo

```sh
npm ci
npm run web
```

Open the local URL printed by the server. Load the sample, run a preflight, then select a real PDF to see the signature check change. The browser reads at most 64 bytes per selected file; it does not upload, link-check, or submit anything.

## Run with MCP

```sh
npm run demo
npm test
```

The demo client starts a real MCP stdio connection, discovers the available tools, and runs `check_entry` against a synthetic manifest. For an MCP host, configure command `node` with the absolute path to `src/mcp.mjs` as the only argument, from this installed checkout. The tools are `get_event_rules` and `check_entry`. The latter takes `{ "manifest": { ... } }`; see `fixtures/example.json` for fields. To supply file evidence, pass `name`, `size` in bytes, and optional `hex` for up to the first 64 bytes. URL checks do not make network requests. User notes are attestations, not independently verified proof. `PREFLIGHT COMPLETE` never means submitted or accepted.

The front end and MCP server share `web/check.mjs` and `web/rules.mjs`. `web/` can be served as static files by an HTTPS host. The preview command binds to localhost only. `npm test` runs eight tests including real SDK transport and input validation.

## Source and cutoff

The [lablab platform event page](https://lablab.build/ai-hackathons/agent-stack-48-ai-agents-hackathon) showed Dec 13 07:00 PST. The embedded [event schedule](https://lablab.build/ai-hackathons/agent-stack-48-ai-agents-hackathon#schedule) listed Dec 13 17:00 CET, one hour later. The tool conservatively uses the earlier 15:00 UTC. Check the organizer for updates. The example is not associated with the organizer and cannot check your enrollment state.

Generated brand direction and illustrations are original visual references created with ChatGPT Image; they are not event marks or evidence that a depicted workflow was run. Runtime proof is the local SDK test log and browser recording.
