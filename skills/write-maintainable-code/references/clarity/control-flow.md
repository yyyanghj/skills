# Keep the main flow visible

A reader should be able to scan the entry point and tell what happens, in what order, and where the work stops. Deep nesting makes readers remember open conditions. A chain of helpers makes them reconstruct the sequence. Both hide the shape of the same operation.

| Where the reader loses the thread | Example |
| --- | --- |
| Too many conditions to remember | [Guard clauses](#remove-nesting-without-changing-which-check-wins) |
| The next step lives in another function | [One entry point](#put-the-whole-sequence-in-one-place) |
| The order of completion is uncertain | [Concurrent reads](#show-where-parallel-work-joins) |

## Remove nesting without changing which check wins

Check permission before lock status. A caller without edit access must get the same error whether the document is locked or not.

### Before

```ts
interface DocumentAccess {
  canEdit: boolean;
  isLocked: boolean;
}

function saveDocument(access: DocumentAccess, persist: () => void): void {
  if (access.canEdit) {
    if (!access.isLocked) {
      persist();
    } else {
      throw new Error("Document is locked");
    }
  } else {
    throw new Error("Edit permission required");
  }
}
```

### After

```ts
interface DocumentAccess {
  canEdit: boolean;
  isLocked: boolean;
}

function saveDocument(access: DocumentAccess, persist: () => void): void {
  if (!access.canEdit) throw new Error("Edit permission required");
  if (access.isLocked) throw new Error("Document is locked");

  persist();
}
```

The guards finish the rejected cases before the write. Test the case where both guards apply. Reversing them would disclose lock state. Keep nesting when it defines a real scope, such as cleanup in a `finally` block.

## Put the whole sequence in one place

Each function below is short and flat. To learn whether an empty report gets published or whether a failed upload triggers an announcement, a reader still has to follow the chain to its end.

### Before

```ts
interface ReportService {
  readRows(): Promise<string[]>;
  upload(rows: string[]): Promise<string>;
  announce(url: string): Promise<void>;
}

async function publishReport(service: ReportService): Promise<void> {
  const rows = await service.readRows();
  await processRows(service, rows);
}

async function processRows(service: ReportService, rows: string[]): Promise<void> {
  if (rows.length > 0) await sendReport(service, rows);
}

async function sendReport(service: ReportService, rows: string[]): Promise<void> {
  const url = await service.upload(rows);
  await service.announce(url);
}
```

### After

```ts
interface ReportService {
  readRows(): Promise<string[]>;
  upload(rows: string[]): Promise<string>;
  announce(url: string): Promise<void>;
}

async function publishReport(service: ReportService): Promise<void> {
  const rows = await service.readRows();
  if (rows.length === 0) return;

  const url = await service.upload(rows);
  await service.announce(url);
}
```

Leave reading, uploading, and announcing in the service. Keep the decision to continue and the order of effects in the entry point. A reader can now verify the empty case and the upload dependency without opening any other function.

Use the same test for callbacks. Keep a callback that represents an event or a real scheduling boundary. Inline a synchronous callback whose only job is to continue to the next step.

## Show where parallel work joins

Reading top to bottom does not require serial execution. These two independent reads can overlap. Rendering needs both results.

```ts
interface ReportSource {
  readTitle(): Promise<string>;
  readRows(): Promise<string[]>;
}

async function renderReport(source: ReportSource): Promise<string> {
  const [title, rows] = await Promise.all([
    source.readTitle(),
    source.readRows(),
  ]);

  return [title, ...rows].join("\n");
}
```

Both reads start before the wait. If either rejects, the other may still be running. Preserve that distinction when cancellation, cleanup, or a side effect depends on completion. Avoid changing sequential work into concurrent work during a readability refactor.
