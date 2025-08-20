<script>
	import Box from './Box.svelte';
</script>

<svelte:head>
	<link rel="stylesheet" href="https://webring.nekoweb.org/onionring.css" />
</svelte:head>

<aside>
	<section class="nkko-card logo">
		<h1>nkko</h1>
	</section>

	<nav class="nkko-card box">
		<a href="/about"><span class="icon-info"></span> about</a>
		<a href="/projects"><span class="icon-library"></span> projects</a>
		<a href="/blogs"><span class="icon-sticky-note"></span> blogs</a>
		<a href="/members"><span class="icon-users-round"></span> members</a>
	</nav>

	<Box title="stuff" noSet>
		<div id="nekowebring">
			<script
				type="text/javascript"
				src="https://webring.nekoweb.org/onionring-variables.js"
			></script>
			<script type="text/javascript" src="https://webring.nekoweb.org/onionring-widget.js"></script>
		</div>
	</Box>
</aside>
