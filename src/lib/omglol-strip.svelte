<script lang="ts">
	import { onMount } from "svelte";

	type Status = { emoji: string; content: string; url: string };

	const STATUS_API = "https://api.omg.lol/address/tk/statuses/";

	let status: Status | null = null;

	onMount(async () => {
		try {
			const res = await fetch(STATUS_API);
			if (!res.ok) return;
			const body = await res.json();
			const first = body?.response?.statuses?.[0];
			if (!first) return;
			status = {
				emoji: first.emoji ?? "",
				content: first.content ?? "",
				url: first.external_url ?? `https://tk.omg.lol/statuses/${first.id}`
			};
		} catch {
			// Fail quietly. The strip then shows only the links.
		}
	});
</script>

<div class="flex flex-wrap items-center justify-center gap-x-4 px-2 py-1 text-sm opacity-70">
	<a rel="me" href="https://blog.kingking.io">blog</a>
	<a rel="me" href="https://tk.omg.lol/now">now</a>
	<a rel="me" href="https://tk.omg.lol">tk.omg.lol</a>
	{#if status && status.content}
		<a href={status.url} class="truncate max-w-full">{status.emoji} {status.content}</a>
	{/if}
</div>
