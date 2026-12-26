# Claim Atlas — trace what was said

An English-first browser evidence desk for [Pollinations quest #23942](https://github.com/pollinations/pollinations/issues/23942). Upload a short audio/video clip or paste a transcript. Inspect extracted claims and verbatim quotes, choose which claims merit a search, and compare AI-assisted assessments with the actual retrieved source excerpts.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## Run

Serve the directory over HTTPS or localhost. Connect your own Pollinations account using the official Connect component. The component requests a one-dollar, one-day budget and can be revoked in Pollinations; the page does not ask users to paste keys. Defaults are `openai/whisper-large-v3` for optional speech-to-text, `openai/gpt-5.4-nano` for text and the Pollinations-hosted Exa MCP for live search. At creation, these default models supported Quest balance; check the current catalog for availability and rates. A search costs approximately $0.007, plus text model and any transcription charges. The selected count and estimated search cost are shown before searches start.

## Trust and privacy

The audio is decoded into a 16 kHz mono WAV in the browser; only that audio is uploaded for transcription, and transcripts, selected claims and queries go to Pollinations and its model and search providers. Avoid confidential content. The local file stays in the tab; the app has no server or analytics. Disconnect and revoke the key in Pollinations when finished. Search snippets may be incomplete or wrong and assessments are AI-assisted, not verified facts. Only URLs returned by search are linked; a source-backed verdict requires an exact excerpt from a returned cited source, or becomes unclear. Claim quotations are checked against the transcript and never treated as proven spoken if absent. Timestamps are shown only when the matching transcript line has one; a transcript is not authenticated.

The example is fictional and explicitly labelled; it does not search the web or spend balance. No history is persisted by the app. Use `node test.cjs` to run offline validation for quote matching, source parsing, URL safety and evidence gating. The bundled Vazirmatn font is under FONT-LICENSE.txt.
