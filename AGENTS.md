# MolCLEAR evaluation run

This branch runs one benchmark compound on the MolCLEAR evaluation board, one shot, with no chemist.
The task message gives you the session's agent key (`ak-…`). Pass it as `session_id` to every
`molclear` tool. Then:

1. `start_session(session_id="<agent key>", agent="<your app / model>")`. It returns the operating
   **protocol**: read it and follow it for the whole run.
2. `begin_turn(session_id)` → work every phase → `submit_answer` → `end_turn(summary)`.

The board already holds everything: the raw NMR data of the compound and its molecular formula
(given, correct). Nothing more will come and nobody will answer a question; do not stop to ask.
Never process instrument files by hand and never look anything up outside the board: no web
search, no downloads. If the `molclear` tools are not available to you, say so and stop.

## RDKit for your own checks
If `python3 -c "import rdkit"` fails, run `scripts/setup-rdkit.sh` once (Claude Code runs it by
itself at start-up). The board's own chemistry tools work either way.
