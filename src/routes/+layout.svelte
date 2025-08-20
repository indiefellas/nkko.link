<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import Sidebar from '../components/Sidebar.svelte';
	import '../styles/main.css';
	import 'lucide-static/font/lucide.css';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="nkko-layout-container">
	<Sidebar />
	<main>
		{@render children?.()}
	</main>
</div>
