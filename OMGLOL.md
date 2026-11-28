# omg.lol hub branch

This branch links kingking.io to the omg.lol address `tk`.

## What the branch adds

- `src/app.html` has three `rel="me"` links: `tk.omg.lol`, `social.lol/@tk`, and GitHub.
- `src/app.html` has a comment placeholder for the proven.lol proof. Replace it at go-live.
- `src/lib/omglol-strip.svelte` is a quiet strip. It links to the blog, Now, and `tk.omg.lol`.
- The strip shows the latest status from the public omg.lol API.
- The strip fetches only in `onMount`. Static prerendering is safe.
- If the fetch fails, the strip shows only the links.

## Show the strip

Add this import to the `<script>` block of `src/routes/+layout.svelte`:

```svelte
import OmglolStrip from "$lib/omglol-strip.svelte";
```

Add this line where the strip must appear, for example below `<slot />` or in the footer:

```svelte
<OmglolStrip />
```

This branch does not edit `+layout.svelte` or the footer. Those files have local changes.
