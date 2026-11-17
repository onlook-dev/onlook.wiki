# Artifacts

An Artifact is a quick HTML sketch that you make inside a project and keep. Use it to explore an idea, then share it without touching your codebase.

## What to know

- **Stored outside your repo.** An Artifact lives in Onlook's own data folder, not in any git checkout, so it outlives the project where you drew it.
- **One HTML document.** Each Artifact is a single HTML document with a manifest and its local files.
- **Sandboxed.** An Artifact renders on the canvas in its own isolated origin, with no storage and no network access. It is not your running app, which a frame shows.
- **Removing is not deleting.** Removing an Artifact from the canvas leaves it in your library. Only an explicit delete destroys it, and then it is gone everywhere it was placed.
- **Same Artifact, many places.** Placing, duplicating, or pasting an Artifact uses the same Artifact, so an edit shows everywhere. Only the agent's fork action makes a copy under a new id.

## Make and export one

1. Ask the agent to make an Artifact, or to convert a frame into one.
2. Edit it by prompting the agent. Direct text editing works only on static HTML.
3. Export it with the export button in the upper right corner of the frame.

Export formats:

- HTML, as one self-contained file
- PNG and JPEG
- PDF, printed on A4 sheets

Onlook checks content for private data and unsupported references before the save dialog opens.

## Importing

Onlook can import one HTML document along with the files it references inside a project worktree: classic JavaScript, CSS, PNG and JPEG images, and WOFF and WOFF2 fonts. It rejects symlinks and missing, remote, module, and dynamic dependencies.
