<script>
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import PricingCards from '$lib/PricingCards.svelte';
	
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>
<PricingCards />

{@render children?.()}
