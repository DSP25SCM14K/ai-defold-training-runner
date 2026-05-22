# AI Defold Training Runner

Defold starter project for synthetic agent telemetry. It runs a deterministic 2D navigation loop and writes compact JSONL-style training records.

## What It Does

- Simulates multiple agents moving toward goals.
- Adds obstacle penalties and reward shaping.
- Writes observations to Defold's save path.
- Uses a single collection and controller script so it stays easy to inspect.

## Run

1. Install Defold.
2. Open this folder.
3. Build and run.
4. Check the app save directory for `defold_ai_observations.jsonl`.

## AI Training Use

The records can be used for offline policy learning, reward-model experiments, and tiny imitation-learning demos without needing art assets.

