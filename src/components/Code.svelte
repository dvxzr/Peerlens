<script lang="ts">
  import { highlightCode } from "../lib/highlight";
  // Code text, syntax-highlighted by the language of `path` once it loads; plain text until then or if unknown.
  let { code, path }: { code: string; path: string } = $props();
  let html = $state<string | null>(null);
  $effect(() => {
    const c = code, p = path;
    html = null;
    highlightCode(c, p).then((h) => { if (c === code && p === path) html = h; });
  });
</script>

<!-- `html` is highlight.js output: escaped text and hljs spans only (checked in highlightCode). -->
{#if html !== null}{@html html}{:else}{code}{/if}
