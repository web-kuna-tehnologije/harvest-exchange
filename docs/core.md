# Core implementation · 16 estimated hours

1. **Domain model (6 h).** Translate seasonal yields, cold storage and contract fulfillment into named state fields, units, validity rules and transition operators. Write a deterministic, seeded scenario format and a validator. Define observable invariants for inventory conservation, spoilage accounting and transparent prices.
2. **Executable baseline (6 h).** Implement a CLI that validates and runs a minimal fixture, shows current state, and exports an ordered event trace. Build the baseline needed to trigger the required scenario in the README and test that its preconditions hold.
3. **Storage and replay (4 h).** Persist input, seed, ordered events and snapshots. Add format versioning. Verify that clean replay and interrupted resume produce equivalent domain state.

Exit evidence: documented CLI commands, one versioned fixture, invariant assertions and a replay comparison.
