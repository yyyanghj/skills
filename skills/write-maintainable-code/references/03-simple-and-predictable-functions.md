# Simple and Predictable Functions

A reader should be able to reason from a function's inputs and the contracts it calls. Identify what it reads, what it changes, and what result it promises. A cohesive function can be long. Extract a step when its name and contract let the reader skip the implementation.

## Separate independent choices

A list can hide archived items and show newest items first. Changing sort direction should never change which items appear. Treat filtering and ordering as independent decisions. A mode for each combination makes the caller learn four names for two choices.

```ts
interface Note {
  id: string;
  createdAtMs: number;
  isArchived: boolean;
}

interface ListOptions {
  includeArchived: boolean;
  order: "oldest" | "newest";
}

function listNotes(notes: readonly Note[], options: ListOptions): Note[] {
  const visible = notes.filter(
    (note) => options.includeArchived || !note.isArchived,
  );

  if (options.order === "oldest") {
    return visible.sort((a, b) => a.createdAtMs - b.createdAtMs);
  }
  return visible.sort((a, b) => b.createdAtMs - a.createdAtMs);
}
```

The filter creates a new array even when all notes are visible. Sorting it leaves the caller's order intact. Sorting ascending and then reversing would also reverse ties. Keep the input order for equal timestamps in both directions.

## Keep effects at the point of coordination

Compute decisions from explicit inputs. Read the clock, access storage, and report outcomes where the order of effects is visible. Capture a value once when a decision needs a consistent view of it.

```ts
interface Draft {
  title: string;
  body: string;
}

interface DraftStore {
  save(draft: Draft): Promise<void>;
}

async function saveDraft(
  draft: Draft,
  store: DraftStore,
  onSaved: () => void,
): Promise<void> {
  const title = draft.title.trim();
  if (!title) throw new Error("Title is required");

  await store.save({ ...draft, title });
  onSaved();
}
```

Only a successful write triggers the notification. If the notification throws, the write has already completed. Retrying the whole operation could repeat that write. Keep the effects distinct when deciding how to recover.

## Decide what belongs together

Keep a transformation near its only caller while its meaning depends on the surrounding steps. Pull it out when it becomes an independently testable rule. Avoid implicit reads of mutable globals and undocumented mutation of inputs. Local mutation is fine when the caller cannot observe intermediate states.
