<script lang="ts">
	import { page } from '$app/state';
	import { resolve } from '$app/paths';
	import Icon from '#lib/components/Icon.svelte';
	import Logo from '#lib/components/Logo.svelte';
	import { i18n } from '#lib/i18n.svelte.ts';
</script>

<svelte:head>
	<title>404 — Veyra</title>
</svelte:head>

<section class="error-page">
	<div class="error-card">
		<Logo size={72} />
		<span class="error-code">{page.status}</span>
		<h1>{i18n.locale === 'ja' ? 'ページが見つかりませんでした。' : 'This page could not be found.'}</h1>
		<p>
			{i18n.locale === 'ja'
				? 'URL が変わったか、ページが存在しない可能性があります。'
				: 'The URL may have changed, or the page may not exist.'}
		</p>
		<a class="btn btn-primary" href={resolve('/')}>
			<Icon name="arrow-right" size={16} />
			{i18n.locale === 'ja' ? 'ホームへ戻る' : 'Back to home'}
		</a>
	</div>
</section>

<style>
	.error-page {
		display: grid;
		place-items: center;
		min-height: 60vh;
		padding: 60px 24px;
	}
	.error-card {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 14px;
		max-width: 460px;
		padding: 40px 32px;
		border: 1px solid var(--border);
		border-radius: 22px;
		background: var(--bg-elev);
		box-shadow: var(--shadow);
		text-align: center;
	}
	.error-code {
		font-size: 12px;
		font-weight: 750;
		letter-spacing: 0.14em;
		color: var(--accent-3);
	}
	h1 {
		font-size: 1.5rem;
		letter-spacing: -0.03em;
	}
	p {
		color: var(--muted);
		font-size: 14px;
	}
</style>
