# Debiased Prompt Builder

**Behavioral Economics × Prompt Engineering — an interactive tool**

A web application that generates optimized agent system prompts by applying 8 behavioral-economic principles. Every prompt is choice architecture. Every agent is a bounded rational actor. This tool mitigates the systematic biases that affect all LLM-based agents.

## How It Works

Select an agent role (Coder, Researcher, Trader) and task type, and the engine generates a debiased system prompt with:

- **Anti-Anchoring**: Corrected tool ordering so high-value tools aren't neglected
- **Anti-Confirmation Bias**: Forced disconfirmation steps before forming hypotheses
- **Escalation Circuit Breaker**: Automatic reflection after N consecutive failures
- **Uncertainty Calibration**: Explicit confidence reporting requirements
- **Loss Aversion Management**: Action/inaction cost comparison
- **Frame-Neutral Language**: Task phrasing that avoids binary/confirmation frames
- **Precommitment**: Session-start approach statement prevents goal drift
- **Feedback Timing**: Intermediate checkpoints prevent error compounding

Each generation also produces a **Bias Mitigation Report** showing which biases are addressed.

## Biases Mitigated

| Bias | Mitigation |
|---|---|
| Anchoring | Corrected tool order + multi-option requirement |
| Confirmation Bias | Forced disconfirmation step |
| Escalation of Commitment | Circuit breaker after N failures |
| Overconfidence | Explicit confidence reporting |
| Loss Aversion | Action/inaction cost comparison |
| Framing Effects | Frame-neutral task language |
| Status Quo / Drift | Precommitment statement |
| Feedback Delay | Intermediate evaluation checkpoints |

## The Research

Built from Bridge #2 of the Vault Cross-Domain Publication Series: **Behavioral Economics × Prompt Engineering** — mapping Kahneman & Tversky's Prospect Theory, Thaler & Sunstein's Nudge Theory, and the Heuristics & Biases program onto agent prompt failures.

## Project Structure

```
debiased-prompt-builder/
├── index.html       # UI (Vercel-style, single-page)
├── js/engine.js     # Prompt generation engine (3 roles x 3 tasks = 9 configurations)
├── README.md        # This file
└── docs/            # GitHub Pages deployment
```

## Usage

Open `index.html` in a browser. Select a role and task, optionally describe the task, and click "Generate Debiased Prompt." Copy the output and use it as your agent's system prompt.

## License

MIT
