<script>
	import favicon from '#lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<nav>
	<a href="/">My caffeine tracker</a>
	<a href="/Profile">My profile</a>
	<a href="/marketplace">Marketplace</a>
</nav>

<style>
	nav{
		display:flex;
		flex-direction:row;
		gap:10px;
	}
</style>

{@render children()}
