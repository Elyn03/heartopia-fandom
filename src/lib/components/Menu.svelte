<script>
	const menuItems = [
		{ name: 'Home', href: '/' },
		{ name: 'About', href: '/about' },
		{ name: 'Contact', href: '/contact' }
	];
</script>

<style>
	.menu {
		display: flex;
		justify-content: space-between;
		background-color: #333;
		padding: 1rem;
	}
</style>

<div class="menu">

	{#each menuItems as item}
		<a href={item.href}>{item.name}</a>
	{/each}
</div>
