# Keep independent choices orthogonal

Change one choice while holding the others fixed. If unrelated results change too, check for an implicit dependency between options. Separate policy from mechanism and expose only the capabilities each consumer uses.

## Filter membership independently of order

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

Check all four combinations. Changing only the direction must preserve the IDs. Changing only archive visibility must preserve the relative order of the previously visible notes.

## Recognize a real constraint

An exclusive choice between sorting by title and sorting by date belongs in one field. Two booleans would allow both or neither to be selected and force every caller to learn a tie-breaking rule. Use separate options for choices that genuinely combine, and a single variant for mutually exclusive alternatives.
