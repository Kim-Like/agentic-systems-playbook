# Audit Agent Side Effects Against a Declared Footprint

Agents that run with broad device or filesystem access can quietly produce side effects nobody asked for: files written, data captured, resources consumed. This pattern has the agent declare its expected footprint before a task, then compares the observed footprint against that declaration after the task. It prevents silent over-collection and unexplained residue. Anyone running agents with real tool access needs it, especially where the agent touches sensitive data such as images, credentials, or personal records.

## The problem

An operator pointed an agent at a machine to investigate why storage was filling up. The agent scanned directories, ran a few commands, and reported a plausible cause. Later, a manual look found a large number of sensitive image files that had been accumulating on the device for a long time. Nothing in the agent's report mentioned them, because nobody had asked it to enumerate what was written, only to explain the symptom.

The failure is not that the agent did something wrong. The failure is that the system had no record of what the device, tools, and agent were collectively producing. The only reason the residue was found is that someone happened to look. If the agent itself had written files during its investigation, such as caches, thumbnails, or copied samples, there would have been no way to tell those apart from the pre-existing mess.

The common defense is to log every tool call. A call log tells you what the agent invoked. It does not tell you what changed on disk, what was sent over the network, or what a tool did internally. A regex blocklist on commands is weaker still: it matches strings, and a tool that writes sensitive data as a side effect never has to spell out a forbidden word. Neither is a control over outcomes.

## The pattern

Compare state, not commands.

1. **Declare.** Before the task starts, the agent (or the task definition) states an allowed footprint: the directories it may write to, the maximum number and total size of new files, and the data categories it may read.
2. **Snapshot.** Record a manifest of the watched locations before the run: path, size, and modification time for each entry.
3. **Run.** Execute the task normally.
4. **Snapshot again.** Record the manifest after the run, using the same procedure and the same watched locations.
5. **Diff.** Compute created, modified, and deleted entries.
6. **Check against the declaration.** Any change outside the allowed write paths is a violation. Any change inside them that exceeds the count or size limit is a violation.
7. **Report.** Attach the diff and the verdict to the task result. A violation marks the task as needing review, whatever the agent's own summary says.
8. **Reset.** Discard both manifests after reporting. The next task starts with a fresh declaration and fresh snapshots.

The check runs outside the agent's control. The agent does not compute its own diff, because the point is an independent record.

## Reference implementation sketch

```ts
type Entry = { size: number; mtimeMs: number };
type Manifest = Map<string, Entry>;

interface Footprint {
  watched: string[];        // locations to snapshot
  writableUnder: string[];  // path prefixes the task may change
  maxNewFiles: number;
  maxNewBytes: number;
}

interface Diff {
  created: string[];
  modified: string[];
  deleted: string[];
}

function diffManifests(before: Manifest, after: Manifest): Diff {
  const created: string[] = [];
  const modified: string[] = [];
  const deleted: string[] = [];
  for (const [path, e] of after) {
    const old = before.get(path);
    if (!old) created.push(path);
    else if (old.size !== e.size || old.mtimeMs !== e.mtimeMs) modified.push(path);
  }
  for (const path of before.keys()) {
    if (!after.has(path)) deleted.push(path);
  }
  return { created, modified, deleted };
}

function underAllowed(path: string, prefixes: string[]): boolean {
  return prefixes.some(p => path.startsWith(p));
}

async function runAudited(
  fp: Footprint,
  snapshot: (roots: string[]) => Promise<Manifest>,
  task: () => Promise<string>,
) {
  const before = await snapshot(fp.watched);
  const result = await task();
  const after = await snapshot(fp.watched);

  const diff = diffManifests(before, after);
  const violations: string[] = [];

  for (const p of [...diff.created, ...diff.modified, ...diff.deleted]) {
    if (!underAllowed(p, fp.writableUnder)) {
      violations.push(`change outside allowed paths: ${p}`);
    }
  }

  const newInAllowed = diff.created.filter(p => underAllowed(p, fp.writableUnder));
  if (newInAllowed.length > fp.maxNewFiles) {
    violations.push(`too many new files: ${newInAllowed.length}`);
  }
  const newBytes = newInAllowed.reduce((sum, p) => sum + (after.get(p)?.size ?? 0), 0);
  if (newBytes > fp.maxNewBytes) {
    violations.push(`too many new bytes: ${newBytes}`);
  }

  return { result, diff, violations, needsReview: violations.length > 0 };
}
```

The manifests are local to each call, so nothing carries over between tasks. Path matching here is a plain prefix check; a real version should normalize paths first so that `..` segments and symlinks cannot slip past it.

## What this does not catch

- **Anything outside the watched locations.** The diff only sees what you snapshot. Writes elsewhere are invisible.
- **Network egress.** Data sent off the machine leaves no file diff. You need a separate control, such as an egress allowlist and request logging.
- **Reads.** Reading sensitive data changes no manifest entry. The declared read categories in the footprint are documentation unless you enforce them with permissions.
- **Short-lived files.** A file created and deleted during the run appears in neither snapshot.
- **Pre-existing problems.** The diff shows what changed during the task. It does not find residue that was already there, which is what started the story above. That needs a separate baseline audit.
- **Same-size, same-time rewrites.** Comparing size and modification time can miss content changes that preserve both. Add content hashes for files where that matters.
- **Concurrent writers.** Other processes writing to watched paths during the run will show up as violations attributed to the task.

## Apply it in your system

1. **Write a footprint for each task type.** Start narrow: one scratch directory, a small file count, a small byte budget. Widen only when a real task needs it.
2. **Run the snapshot and diff in the harness, not in the agent.** Give the agent no tool that edits manifests or the footprint.
3. **Treat a violation as a review gate.** Do not let the agent's own summary close the task when the diff disagrees with it.
4. **Run a baseline audit separately.** Before trusting any diff, inventory sensitive data classes already present on the machines your agents touch, so old residue is not mistaken for new behavior or ignored entirely.
5. **Pair it with egress and permission controls.** Use this pattern for filesystem outcomes, and enforce reads and network access with their own mechanisms.
