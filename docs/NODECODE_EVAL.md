# Nodecode evaluation adapter

This optional source-checkout adapter evaluates prompt behavior through a third-party text API. It does not generate Seedance videos and is excluded from the installed skill payload.

The [Cyber v1 documentation](https://nodecode.ai/docs/cyber), reviewed 2026-12-10, documents the Anthropic Messages wire at `https://api.nodecode.ai/v1/messages`, `Authorization: Bearer` authentication (`NODECODE_API_KEY`, keys starting `sk-nc-` from [API keys](https://nodecode.ai/account/keys)), and the `nodecode-cyber-v1` model. The adapter deliberately accepts only `nodecode-cyber-v1`. Other models in the `/v1/models` catalog (such as classifier or image models) need separate response-contract review before being enabled here.

Preview without credentials, network activity, or ledger writes:

```bash
python scripts/eval_run.py --provider nodecode --limit 1
```

After confirming account access, pricing, and permission to send the selected source material, supply `NODECODE_API_KEY` through the environment. An explicitly authorized, bounded run is:

```bash
python scripts/eval_run.py --provider nodecode --live --limit 1 \
  --max-calls 3 --max-output-tokens 3300 --ledger eval-runs/nodecode-smoke.md
```

These ceilings limit requests and reserved output tokens, not currency. Because `nodecode-cyber-v1` is a reasoning model by default and `max_tokens` covers thinking tokens, the adapter explicitly sends `"thinking": {"type": "disabled"}` so planner and judge calls stay within the harness output-token budgets and unrequested thinking blocks continue to fail closed. Response model names must match `nodecode-cyber-v1` exactly, `stop_sequence` must be present and `null` on `end_turn`, and unknown envelope or usage fields fail validation. Model names remain provider-controlled and are not immutable version pins.

Offline CI validation uses response fixtures and socket-blocking transport mocks. One bounded live smoke run confirmed the `nodecode-cyber-v1` Messages envelope; no maintainer live quality comparison was performed for this integration. Provider privacy or security claims are not evidence that this harness or an agent's tool execution is protected.
