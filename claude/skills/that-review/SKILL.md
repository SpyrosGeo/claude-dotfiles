---
name: that-review
description: "Dual code review: runs the ponytail-review skill and the code-review skill in two parallel sub-agents, then verifies every finding against the real code and confirms or pushes back on it. Use for /that-review."
disable-model-invocation: true
---

# That Review

Two independent reviews, one judge. The sub-agents find problems. You, the main thread, decide which findings are real.

## 1. Pin the scope

- Argument given (branch, ref, commit range, PR, files): review that.
- No argument: the uncommitted changes (staged + unstaged + untracked). None? The last commit (`HEAD~1..HEAD`).

Resolve it before spawning anything:

- PR number or link: run `gh pr view <n> --json baseRefName,headRefOid`, then `git fetch origin <baseRefName> <headRefOid>`. The diff command is `git diff origin/<baseRefName>...<headRefOid>`.
- Confirm refs exist (`git rev-parse <ref>`).
- Uncommitted scope: `git diff HEAD` does not show untracked files. Add every `??` path from `git status --porcelain` to the changed-file list, marked "untracked: read the whole file".
- Confirm the diff is non-empty (untracked files count). Empty diff or bad ref: stop and tell the user.
- Write down the exact diff command (e.g. `git diff HEAD`, `git diff HEAD~1..HEAD`, `git diff main...HEAD`) and the list of changed files. Both sub-agents get the same ones.
- When the reviewed code is not the working tree (the scope ends at a ref other than `HEAD`, e.g. a PR or `main...feature` while another branch is checked out), write down the read rule: "read files with `git show <ref>:<path>`, not from disk". Both sub-agents get it, and you follow it in step 3. Do not check out the ref.

## Severity scale

One scale for every finding. Both sub-agents get it.

- `critical`: bug, security hole, data loss.
- `major`: breaks at the expected load, risky logic without a test, Spec requirement missing or implemented wrong.
- `minor`: real slowness, duplication, breach of a documented repo standard.
- `nit`: code smell, small speed-up, shorter form.

## 2. Spawn both reviews in parallel

Send both Agent calls in one message. Use `subagent_type: general-purpose`. Each prompt is self-contained: it holds the scope, the diff command, the changed files, the read rule (if any) and the severity scale, pasted in full.

**Agent A: ponytail review**

> Invoke the skill `ponytail:ponytail-review` with the Skill tool and follow it. Review exactly this scope: <scope>. Diff command: `<diff command>`. Changed files: <files>. Read rule: <read rule, or "read from disk">. Severity scale: <scale>. Severity: use the scale given, mapping your groups onto it: Must fix → `critical` or `major`; Should fix → `major` or `minor`; Nice to have → `nit`. Do not edit any file. Return every finding as: `path:line | severity | category | problem | why it matters | suggested fix`. List what you did not check.

**Agent B: code-review skill**

> Invoke the skill `code-review` with the Skill tool and follow it. Review exactly this scope: <scope>. Diff command: `<diff command>`. Changed files: <files>. Read rule: <read rule, or "read from disk">. Severity scale: <scale>. Adaptations: if you cannot spawn sub-agents, run the Standards and Spec axes yourself, one after the other. If the scope is uncommitted changes, use `git diff HEAD` instead of `<fixed-point>...HEAD`, and review the untracked files whole. Pass the changed-file list and the read rule (if any) to your sub-agents. If no spec or issue can be found, skip the Spec axis and say so; do not stop to ask. Ignore the 400-word cap in the sub-agent briefs: report every finding, one line each. Severity: use the scale given. A documented-standard breach is `minor` or higher; a baseline smell is `nit`. Tag each finding with its axis, `Standards` or `Spec`. Do not edit any file. Return every finding as: `path:line | severity | axis | problem | why it matters | suggested fix`.

## 3. Verify every finding yourself

Do not trust either review.

Merge duplicates first: when both reviews report the same problem, keep one entry and mark it as found by both, with each axis that reported it. Agreement raises confidence; it is not proof. Check a finding found by both one tier deeper than its severity says.

Check depth by severity:

- `critical`, `major`: full check. Open the cited line and read the function, its callers and its tests. Find a real input or situation that triggers the problem.
- `minor`: open the cited lines and confirm the claim. Do not trace callers.
- `nit`: do not check. Mark it Uncertain with Evidence "not verified (nit)".

Follow the read rule from step 1 when opening files. For each finding you check:

1. Check the claim against the code. Does the bug happen with real inputs? Does the standard actually exist in the repo's docs? Is the "missing" check already done elsewhere?
2. Give a verdict:
   - **Confirmed**: the problem is real. Cite the evidence (line, caller, input that breaks it).
   - **Rejected**: the claim is wrong or does not apply. Say why, with evidence.
   - **Uncertain**: cannot settle it from the code (needs runtime data, product intent). Say what would settle it.
3. Adjust severity when the reviewer over- or under-rated it, and say so.

If you notice a real problem both reviewers missed while verifying, add it, marked as found by the main thread.

## 4. Report

Report only. Do not edit code.

Order: Confirmed (most severe first), then Uncertain, then Rejected.

Per finding:

```
[Confirmed|Uncertain|Rejected] <severity> path:line: <problem>
  Source: ponytail | code-review/Standards | code-review/Spec | both (<axes>) | main thread
  Evidence: <what you checked and found>
  Fix: <suggested fix>   (Confirmed and Uncertain only)
```

End with:

- Count per verdict, per source and per axis (ponytail, Standards, Spec).
- Any area neither review covered (e.g. Spec axis skipped, files not read).
