<script>
	import Menu from '$lib/components/Menu.svelte';

	let count = 0;

	function handleClick() {
		count += 1;
	}
</script>

<Menu />

<h1>Welcome to SvelteKit</h1>
<p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
<button on:click={handleClick}>
	Count is {count}
</button>