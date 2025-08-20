<script>
    async function loadReposWithFilter() {
        let repoResponse = await fetch(`https://api.github.com/users/indiefellas/repos`);
        /** @type {any[]} */
        let repos = await repoResponse.json();

        return repos;
    }
</script>

{#await loadReposWithFilter()}
    <p>Loading repositories...</p>
{:then d} 
    {#if d}
        {#each d as data}
            {#if data.name !== ".github" && !data.fork && data.description && (data.topics.length == 0 || !data.topics.includes('wip'))}
            <a href={data.html_url}>
                <div class="image-card">
                    <div class="gradient"></div>
                    <h2>{data.name}</h2>
                    <p>{data.description}</p>
                </div>
            </a>
            {/if}
        {/each}
    {:else}
        <p>Cannot get repo data.</p>
    {/if}
{:catch error}
    <p>Cannot get repo data, {error}</p>
{/await}