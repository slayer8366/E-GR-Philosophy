# Backup

Approved by the Operator, RECORD.md 2026-12-24-02. What it does not protect against, and what is still open, is in that entry.

**Backup before merge.** Backups are kept on one branch, `backup`, in this repository. The Planner carries out these steps.
1. Before any merge into `main`, the Planner fetches and notes the commit hash of `main` on GitHub.
2. It pushes that exact commit to `backup` on GitHub, never with force. The first push creates the branch and needs the Operator's go.
3. It reads the hashes of `main` and `backup` from GitHub. If they differ, or the push is refused, it stops and reports to the Operator.
4. With the Operator's go for that merge, it prepares a merge commit on top of the noted hash. The go names the commit being merged.
5. Just before pushing, it reads the hash of `main` from GitHub again. If it is not the noted hash, or the push is refused, it stops, discards the prepared merge and reports. It does not pull and push again, and it never forces a push to `main`. Starting again means step 1 and a new go.
6. After the merge, it adds a record entry on a working branch with the noted hash, both hashes from step 3, the merge commit's hash, and the Operator's go in their own words. A stop at step 3 or 5 is recorded too.

Nobody commits work to `backup`, force-pushes it, or deletes it.
