# Branch-specific instructions — Newsroom V3

This branch is isolated for the Workspace Agent validation. Read poc/v3/agent-instructions.md and poc/v3/heartbeat.json from this explicit branch, never default to main. Only write poc/v3/heartbeat.json on poc/workspace-agent-v3, in accordance with the validation instructions. All other inherited files are V2 snapshots, not live configuration. Do not execute their V2 scheduler or publish content. Never merge this branch into main. No production changes.
