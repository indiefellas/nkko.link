<script lang="ts">
	let { children, title, description = "nkko.link", noSet = false } = $props();
</script>

<svelte:head>
    {#if !noSet}
        <title>{title}</title>
        <meta name="description" content={description} />
    {/if}
</svelte:head>

<section class="nkko-card box">
    <div class="card-title">
        <h2>{title}</h2>
    </div>
    <div class="card-content">
        {@render children?.()}
    </div>
</section>