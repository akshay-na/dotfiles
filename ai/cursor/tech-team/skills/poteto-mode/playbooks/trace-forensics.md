### Trace forensics

Offline artifact diagnosis. Do not re-run capture. Distinct from runtime-forensics.

1. Identify format; load with matching tool. Large parse → `Task` `staff-engineer`.
2. Reach queryable shape (e.g. sqlite rows) before deep read.
3. Narrow hot path / retainer / stuck thread.
4. Attribute to source via artifact symbols; say if symbols missing.
5. Paired capture → diff confirm; else strongest hypothesis only. Hand to Bug fix / Perf.

**Reply:** artifact+format / finding / source / paths / confirmed?.
