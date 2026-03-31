# AgentLair + Mastercard Verifiable Intent

End-to-end demo of an AgentLair agent operating within a Mastercard [Verifiable Intent](https://github.com/agent-intent/verifiable-intent) (VI) Autonomous mode delegation chain.

## What it demonstrates

- AgentLair provides the agent's P-256 keypair (bound as `cnf.jwk` in the L2 mandate)
- AgentLair's vault signs L3 credentials on behalf of the agent
- User constraints (amount limits, merchant allowlist, product allowlist) are enforced cryptographically
- Privacy-preserving selective disclosure routing: merchant and network each see only their data
- AgentLair audit trail links to the VI transaction ID for dispute resolution

## Architecture

```
Verifiable Intent  ->  "Did the human authorize this?"
AgentLair          ->  "Who is this agent, and what did it do?"
Together           ->  Complete, auditable, privacy-preserving agent commerce
```

## Setup

This demo runs against the Verifiable Intent Python SDK.

```bash
# Clone the VI SDK
git clone https://github.com/agent-intent/verifiable-intent
cd verifiable-intent

# Install with dev dependencies
pip install -e ".[dev]"

# Run the demo
python path/to/agentlair_vi_demo.py
```

## AgentLair API integration points

In production, the demo's simulated key operations would be AgentLair API calls:

| Operation | API endpoint | Description |
|-----------|-------------|-------------|
| Get agent public key | `GET /v1/agents/{id}/public-key` | Returns the agent's P-256 JWK |
| Sign L3 credentials | `POST /v1/agents/vi/sign-l3` | Vault signs L3, private key never leaves |
| Verifier key lookup | `GET /.well-known/agent-keys/{kid}/jwks.json` | Public JWKS for verification |

## License

Apache 2.0 - see [LICENSE](../LICENSE).
