# MolCLEAR evaluation run

This run elucidates one compound on the MolCLEAR evaluation board, in one run. The task message
gives you the session's agent key (`ak-…`). Pass it as `session_id` to every `molclear` tool. Then:

1. `start_session(session_id="<agent key>", agent="<your app / model>")`. It returns the operating
   **protocol**: read it and follow it for the whole run.
2. `begin_turn(session_id)` → work every phase → `submit_answer` → `end_turn(summary)`.

The board holds the compound's raw NMR data and its molecular formula (given, correct). Work from
the board's data and its tools through to a submitted answer. If the `molclear` tools are not
available to you, say so and stop.

## RDKit for your own checks
If `python3 -c "import rdkit"` fails, run `scripts/setup-rdkit.sh` once (Claude Code runs it by
itself at start-up). The board's own chemistry tools work either way.
