# Backup

Approved by the Operator, RECORD.md 2026-12-24-02. What it does not protect against, and what is still open, is in that entry.

**Backup before merge.** Backups are kept on one branch, `backup`, in this repository.
1. Before any merge into `main`, the merging agent fetches and notes `main`'s commit hash.
2. It pushes that exact commit to `backup`, never with force.
3. It reads both hashes from the remote. If they differ, or the push is refused, it stops and reports to the Operator.
4. It merges only with the Operator's go for that merge, and only if `main` is still at the noted hash.
5. The record entry for the merge states the hash and the check's result.

Nobody commits work to `backup`, force-pushes it, or deletes it.
