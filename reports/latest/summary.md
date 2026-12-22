## aiculator CI: ✅ all checks passed

| Tests | Passed | Failed | Flaky | Skipped | Time |
|---|---:|---:|---:|---:|---:|
| Linux race | 445 | 0 | 0 | 3 | 339s |
| macOS race | 447 | 0 | 0 | 1 | 409s |
| Linux coverage | 460 | 0 | 0 | 3 | 222s |

**Coverage:** 82.9% of statements, unit and end-to-end tests together.

| Benchmark | Unit | Base | Head | Change | p | Budget |
|---|---|---:|---:|---:|---:|---:|
| internal/api.HTTPHeartbeat | ns/op | 55074 | 53299 ±10% | ~ | 0.699 | 400000 |
| internal/api.HTTPHeartbeat | B/op | 11291 | 11294 ±0% | ~ | 0.394 |  |
| internal/api.HTTPHeartbeat | allocs/op | 112 | 112 ±0% | ~ | 1.000 | 140 |
| internal/auth.Verify | ns/op | 42.4 | 41.5 ±4% | ~ | 0.485 | 2000 |
| internal/auth.Verify | B/op | 80.0 | 80.0 ±0% | ~ | 1.000 |  |
| internal/auth.Verify | allocs/op | 1.0 | 1.0 ±0% | ~ | 1.000 | 3.0 |
| internal/engine.AddAndGrant | ns/op | 61368 | 61364 ±6% | ~ | 0.818 | 600000 |
| internal/engine.AddAndGrant | B/op | 19121 | 19212 ±1% | +0.5% | 0.041 |  |
| internal/engine.AddAndGrant | allocs/op | 190 | 190 ±0% | ~ | 0.093 | 240 |
| internal/engine.GrantCycle | ns/op | 53635 | 54924 ±8% | ~ | 0.485 | 500000 |
| internal/engine.GrantCycle | B/op | 16768 | 16529 ±2% | ~ | 0.132 |  |
| internal/engine.GrantCycle | allocs/op | 176 | 176 ±1% | ~ | 0.485 | 220 |
| internal/engine.HeartbeatWithWaiters | ns/op | 1569 | 1577 ±6% | ~ | 0.818 | 20000 |
| internal/engine.HeartbeatWithWaiters | B/op | 866 | 866 ±0% | ~ | 0.699 |  |
| internal/engine.HeartbeatWithWaiters | allocs/op | 5.0 | 5.0 ±0% | ~ | 1.000 | 12.0 |
| internal/store.MarshalTaskPointer | ns/op | 1563 | 1511 ±5% | ~ | 0.310 |  |
| internal/store.MarshalTaskPointer | B/op | 712 | 712 ±0% | ~ | 1.000 | 900 |
| internal/store.MarshalTaskPointer | allocs/op | 8.0 | 8.0 ±0% | ~ | 1.000 |  |
| internal/store.MarshalTaskValue | ns/op | 1800 | 1762 ±4% | ~ | 0.699 |  |
| internal/store.MarshalTaskValue | B/op | 1864 | 1864 ±0% | ~ | 0.699 |  |
| internal/store.MarshalTaskValue | allocs/op | 10.0 | 10.0 ±0% | ~ | 1.000 |  |
| internal/vlog.Disabled | ns/op | 1.8 | 1.8 ±6% | ~ | 0.394 |  |
| internal/vlog.Disabled | B/op | 0 | 0 ±0% | ~ | 1.000 |  |
| internal/vlog.Disabled | allocs/op | 0 | 0 ±0% | ~ | 1.000 |  |

Base and head ran interleaved on the same runner; a change counts only at p < 0.05 (Mann-Whitney U), which needs at least 4 runs of each.
