# ProofCheck

GenLayer Intelligent Contract (`contracts/ProofCheck.py`, GenVM v0.4) that checks the text of a review against a fixed policy and reports textual
indicators, each backed by an exact quote from the text.

## Reason codes
`INTERNAL_CONTRADICTION`, `PROMOTIONAL_CONTENT`, `SPAM_LIKE_CONTENT`, `OFF_TOPIC_CONTENT`

## Classifications
`NO_CLEAR_SIGNAL`, `SUSPICIOUS_INDICATORS`, `INSUFFICIENT_CONTEXT`

## Methods
| Method | Kind | Description |
|---|---|---|
| `submit_review(subject, nonce, text) -> str` | write | stores the review and returns its key (`owner:nonce`) |
| `evaluate_review(owner, nonce)` | write | owner only; runs the assessment under validator consensus and stores the result |
| `get_review(owner, nonce) -> dict` | view | returns the record and its result |
| `get_policy() -> dict` | view | policy version, reason codes and limits |

## Limits
| Field | Limit |
|---|---|
| review text | 5000 characters and 10000 UTF-8 bytes |
| subject | 3–200 characters |
| nonce | 1–64 characters (`A-Za-z0-9_-`) |
| findings | up to 4, one per reason code |
| quote | 8–200 characters |
| model reply | up to 8000 characters |

## How it works
The model returns only the state and the quotes. The contract derives the offsets and the classification. The validator re-runs the same prompt and
compares the complete canonical result exactly. Nothing is stored before consensus.

## Tests
```bash
pip install -r requirements.txt
export GENVM_VERSION=v0.6.0-rc14
python -m pytest tests/direct tests/audit -q -p no:cacheprovider
```
