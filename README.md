# wang-id

English | [简体中文](README-CN.md)

Snowflake IDs (41-bit millisecond timestamp, 10-bit worker, 12-bit sequence) with deterministic clock injection, rollback clamping, parse helpers and Base62.

0.2 canonical `IdCodec`: epoch 1704067200000; valid worker 0..1023, invalid New.Ok=false; NextAt/Next return -1 on invalid worker, initial pre-epoch clock, exhausted 41-bit timestamp or invalid state, without mutation. Existing valid rollback clamps to last logical time and sequence rollover advances one logical millisecond, never sleeps. One owner per globally unique worker; do not mutate generator fields or restart without caller-owned persisted clock/worker policy. Parse.Ok=false for negative IDs. ToBase62 handles full signed64; TryFromBase62 is exact canonical (no whitespace, leading zero or -0), FromBase62 legacy convenience returns zero on invalid. Mac primary f8303 CWANG=0 strict7/7; no distributed, cryptographic or new native guarantee.
