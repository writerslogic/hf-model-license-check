# Hugging Face Model & Dataset License Check

Open-weight model licenses are not MIT. Llama, Gemma, OpenRAIL and CC-BY-NC terms restrict commercial use, user counts, regions, redistribution and training other models, and fine-tunes inherit the terms of their base model and training data.

This action finds every Hugging Face model and dataset your code loads (`from_pretrained(...)`, `model=`, `repo_id=`, `load_dataset(...)`, `huggingface.co/...` links), follows the lineage on the model cards to base models and datasets, and checks each license clause against **your** use: commercial or not, hosted API or redistributed weights, fine-tuned or not, user count and jurisdiction.

- `CONFLICT` (block): a clause forbids your use, quoted verbatim with its source URL and SHA-256
- `UNDETERMINED` (warn): a license is missing, custom, or ambiguous; never reported as allowed
- `ALLOWED` (pass): no clause conflicts, with the obligations you must meet (attribution, notices, use policies)

Deterministic: a solver evaluates the clauses and no model touches the verdict. $0.50 per run.

Every result is a signed provenance envelope (a W3C Verifiable Credential from `did:web:agents.writerslogic.com`) that binds the verdict and the quoted clauses to a digest of the input and a timestamp. It is saved as the `report` output, and anyone can verify it for free at `POST https://agents.writerslogic.com/api/v1/verify-provenance`.

```yaml
on:
  pull_request:
  workflow_dispatch:
jobs:
  model-licenses:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: writerslogic/hf-model-license-check@v1
        with:
          wallet-private-key: ${{ secrets.WL_WALLET_KEY }}   # USDC on Base; x402 pays per call, no gas
          commercial: true
          distribution: api
```

Payment: either `wallet-private-key` (a dedicated wallet holding a little USDC on Base; each call is an x402 `exact` authorization capped by `max-usdc-per-call`) or `api-key` (a hub API key). Store both as secrets.

`commercial` and `distribution` have no defaults on purpose: they decide which clauses apply. If no Hugging Face references are found, the action exits successfully without calling (or paying for) the agent.

Not legal advice. Outputs: `verdict` (`pass`/`warn`/`block`) and `report`.

## License

[See the license for terms of use.](LICENSE)

## Contributing

[See the contribution guidelines.](CONTRIBUTING.md)

## Security

[Report vulnerabilities through the security policy.](SECURITY.md)
