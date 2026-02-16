# Ambient Week 5 — Web3 Bounded AI Committee

This project implements **Experiment #5**:
> Design a contract that does not over-trust AI.

Core principle:
- AI gives a **recommendation**,
- protocol enforces **bounded rules**,
- human reviewer makes the **final decision**.

## Architecture

1. Off-chain:
   - Multiple Ambient calls produce independent AI reports.
   - Each report is normalized and hashed (`promptHash`, `responseHash`).

2. On-chain:
   - Contract stores report hashes and vote metadata.
   - Applies boundary checks:
     - minimum number of reports,
     - uncertainty handling,
     - confidence threshold,
     - confidence spread / disagreement detection.
   - Requires explicit **human finalization**.

## Files

- `contracts/BoundedAICommittee.sol`
- `scripts/collect_reports.py`
- `ai_reports_for_chain.json` (generated sample)

## Requirements

- Python 3.10+
- `openai` package
- Ambient API key
- (Optional for local EVM test) Node.js 18+ and Hardhat

---

## Quick Run (fast path, no local node)

This verifies off-chain multi-call + auditable hashes.

### PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install openai
$env:AMBIENT_API_KEY="YOUR_NEW_KEY"
python .\scripts\collect_reports.py
