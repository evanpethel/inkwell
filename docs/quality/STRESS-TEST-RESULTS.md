# Stress Test Results

- **Date:** 2026-12-02
- **Target:** inkwell-staging (Render free plan), shared database with production
- **Script:** load-tests/feed-stress.k6.js (ramp: 20 → 100 → 300 → 0 VUs over 2 minutes)
- **Run from:** a local machine through Docker (results depend on test location)

## Result

- **Breaking point:** not reached. 0 of 6,465 requests failed (0.00%) and 100% of status checks passed up to the maximum of 300 virtual users.
- **Latency degraded under load:** median 298 ms, p90 2.69 s, p95 2.9 s, average 989 ms, maximum 33.75 s.
- **Average throughput:** about 54 requests per second.
- **VU count where latency first became unacceptable:** not recorded (the end-of-run summary aggregates all stages).
- **First resource to fail:** none failed; not determined.

## Notes

- The highest latency values likely include the staging instance waking from sleep or requests queueing at peak load; the summary does not separate them.
- The staging and production services share one database, so this test may also have affected production.