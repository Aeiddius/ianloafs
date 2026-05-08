<script lang="ts">
	import '$lib/styles/font.css';
	import '../app.css';
	import Sidebar from '$lib/components/sidebar.svelte';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<header class="container">
	<div class="site-title">
		<span class="logo-icon"></span>
		<a href="/">ianloafs</a>
	</div>
	<nav class="nav">
		<a class="link" href="/">Home</a>
		<a class="link" href="/blog">Blog</a>
		<a class="link" href="/about">About</a>
		<a class="link" href="/tutorials">Tutorialss</a>
	</nav>
</header>

<main class="container">

	<div class="layout">
		{@render children()}
		<Sidebar />
	</div>

</main>


<style>
	.container {
	width: min(100% - 48px, 1000px);
	margin-inline: auto;
	padding-block: 32px;
}
</style>