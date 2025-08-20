<script>
	import Box from "../components/Box.svelte";
    import { page } from '$app/state';
</script>

<Box title={page.status + ' ' + page.error?.message}>
    <h1>{page.status}</h1>
    <p>{page.error?.message}</p>
</Box>