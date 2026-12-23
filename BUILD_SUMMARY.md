# BotArena build summary (sanitized)

Built a single-file static browser app: two deterministic bots seal-bid on 30 delivery orders, seats swapped and replayed (60 rows). Six built-in bots. Five screens: Arena, Replay, Leaderboard, Version Comparison, Developer (JSON export/import with hash verification). Zero network requests.

Tests: same seed twice produced identical duel-log hash; order size/ceiling ranges compliant; winner profit positive, no rule violations; main.ts writes all deliverables to /output and diffs clean against sources; leaderboard computed across all pairings in both seats.

Screenshots rendered from real engine data (seed 42 duel, real leaderboard/comparison results), seed and hash readable.
