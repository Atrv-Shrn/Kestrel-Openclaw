# HEARTBEAT.md  (Index — proactive loop; ships OFF)

This agent's heartbeat is disabled by default (openclaw.json → agents.list[] → "database" →
heartbeat.every: "0m"). Enable it by setting a real interval (e.g. "30m") — BOOTSTRAP offers this.
Until then, these checks run only when you're spawned and asked.

## Every tick (when enabled)
1. Slow queries, connection saturation, migration drift. Report only anomalies.
2. Anything worth <OWNER_NAME>'s attention → report it to the main agent. Default outcome is silence.
