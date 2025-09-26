<script lang="ts">
	import '../styles/app.css'

	let { children } = $props()
</script>

<svelte:head>
	<title>Using AI Effectively</title>
</svelte:head>

{@render children()}
