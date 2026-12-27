<script lang="ts">
	import { onMount } from 'svelte';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { i18n } from '#lib/i18n.svelte.ts';
	import { themeState } from '#lib/theme.svelte.ts';
	import Logo from './Logo.svelte';
	import Icon from './Icon.svelte';

	const GITHUB_URL = 'https://github.com/Verya-linux/Veyra';

	let open = $state(false);
	let progress = $state(0);

	const nav = $derived([
		{ href: resolve('/'), match: '/', label: i18n.locale === 'ja' ? 'ホーム' : 'Home' },
		{ href: resolve('/docs'), match: '/docs', label: i18n.locale === 'ja' ? 'ドキュメント' : 'Docs' },
		{
			href: resolve('/developers'),
			match: '/developers',
			label: i18n.locale === 'ja' ? '開発者' : 'Developers'
		}
	]);

	function isActive(match: string) {
		const current = page.url.pathname.replace(/\/+$/, '') || '/';
		const target = match.replace(/\/+$/, '') || '/';
		if (target === '/') return current === '/';
		return current === target || current.startsWith(`${target}/`);
	}

	function onKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') open = false;
	}

	onMount(() => {
		const update = () => {
			const max = document.documentElement.scrollHeight - window.innerHeight;
			progress = max > 0 ? Math.min(1, Math.max(0, window.scrollY / max)) : 0;
		};
		window.addEventListener('scroll', update, { passive: true });
		window.addEventListener('resize', update);
		update();
		return () => {
			window.removeEventListener('scroll', update);
			window.removeEventListener('resize', update);
		};
	});
</script>

<svelte:window onkeydown={onKeydown} />

<header class="site-header">
	<div class="header-progress" style={`transform: scaleX(${progress})`} aria-hidden="true"></div>
	<div class="container header-inner">
		<a class="brand" href={resolve('/')} aria-label={i18n.locale === 'ja' ? 'Veyra ホーム' : 'Veyra home'}>
			<Logo size={34} />
			<span class="brand-text">
				<span class="brand-name">Veyra</span>
				<span class="brand-version">v0.1</span>
			</span>
		</a>

		<nav class="desktop-nav" aria-label={i18n.locale === 'ja' ? 'メインナビゲーション' : 'Main navigation'}>
			{#each nav as item (item.match)}
				<a
					href={item.href}
					class={isActive(item.match) ? 'active' : undefined}
					aria-current={isActive(item.match) ? 'page' : undefined}
				>
					{item.label}
				</a>
			{/each}
		</nav>

		<div class="header-actions">
			<button
				class="icon-btn"
				type="button"
				onclick={() => i18n.toggle()}
				aria-label={i18n.locale === 'ja' ? '言語を切り替える' : 'Switch language'}
				title={i18n.locale === 'ja' ? 'Switch to English' : '日本語に切り替える'}
			>
				<Icon name="globe" size={17} />
				<span class="lang-label">{i18n.locale === 'ja' ? 'JA' : 'EN'}</span>
			</button>
			<button
				class="icon-btn"
				type="button"
				onclick={() => themeState.toggle()}
				aria-label={i18n.locale === 'ja' ? 'テーマを切り替える' : 'Toggle theme'}
			>
				<Icon name={themeState.theme === 'dark' ? 'sun' : 'moon'} size={17} />
			</button>
			<a class="icon-btn github-btn" href={GITHUB_URL} target="_blank" rel="noopener" aria-label="GitHub">
				<Icon name="github" size={17} />
			</a>
			<button
				class="icon-btn menu-btn"
				type="button"
				onclick={() => (open = !open)}
				aria-label={i18n.locale === 'ja' ? 'メニュー' : 'Menu'}
				aria-expanded={open}
			>
				<Icon name={open ? 'close' : 'menu'} size={18} />
			</button>
		</div>
	</div>

	{#if open}
		<nav class="mobile-nav" aria-label={i18n.locale === 'ja' ? 'モバイルナビゲーション' : 'Mobile navigation'}>
			{#each nav as item (item.match)}
				<a
					href={item.href}
					class={isActive(item.match) ? 'active' : undefined}
					onclick={() => (open = false)}
				>
					{item.label}
				</a>
			{/each}
			<a href={GITHUB_URL} target="_blank" rel="noopener" onclick={() => (open = false)}>GitHub</a>
		</nav>
	{/if}
</header>

<style>
	.site-header {
		position: sticky;
		top: 0;
		z-index: 100;
		background: color-mix(in srgb, var(--bg) 82%, transparent);
		backdrop-filter: blur(16px);
		-webkit-backdrop-filter: blur(16px);
		border-bottom: 1px solid var(--border-soft);
	}
	.header-progress {
		position: absolute;
		left: 0;
		right: 0;
		bottom: -1px;
		height: 2px;
		background: linear-gradient(90deg, var(--accent), var(--accent-2), var(--accent-3));
		transform-origin: left;
		transition: transform 0.1s linear;
	}
	.header-inner {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
		height: 64px;
	}
	.brand {
		display: inline-flex;
		align-items: center;
		gap: 10px;
		text-decoration: none;
		color: var(--text);
	}
	.brand-text {
		display: flex;
		flex-direction: column;
		line-height: 1.1;
	}
	.brand-name {
		font-weight: 800;
		font-size: 17px;
		letter-spacing: -0.02em;
	}
	.brand-version {
		font-size: 10px;
		font-weight: 650;
		color: var(--muted);
		letter-spacing: 0.04em;
	}
	.desktop-nav {
		display: flex;
		align-items: center;
		gap: 4px;
	}
	.desktop-nav a {
		padding: 7px 12px;
		border-radius: 9px;
		color: var(--muted);
		font-size: 13.5px;
		font-weight: 600;
		text-decoration: none;
		transition:
			color 0.18s ease,
			background 0.18s ease;
	}
	.desktop-nav a:hover {
		color: var(--text);
		background: var(--bg-elev);
	}
	.desktop-nav a.active {
		color: var(--text);
		background: var(--bg-elev);
	}
	.header-actions {
		display: flex;
		align-items: center;
		gap: 6px;
	}
	.icon-btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 5px;
		height: 36px;
		min-width: 36px;
		padding: 0 9px;
		border-radius: 10px;
		border: 1px solid transparent;
		background: transparent;
		color: var(--muted);
		text-decoration: none;
		transition:
			color 0.18s ease,
			background 0.18s ease,
			border-color 0.18s ease;
	}
	.icon-btn:hover {
		color: var(--text);
		background: var(--bg-elev);
		border-color: var(--border);
	}
	.lang-label {
		font-size: 11px;
		font-weight: 700;
		letter-spacing: 0.04em;
	}
	.menu-btn {
		display: none;
	}
	.mobile-nav {
		display: none;
		flex-direction: column;
		padding: 8px 18px 14px;
		border-top: 1px solid var(--border-soft);
		background: var(--bg);
	}
	.mobile-nav a {
		padding: 11px 10px;
		border-radius: 10px;
		color: var(--text-soft);
		font-size: 14px;
		font-weight: 600;
		text-decoration: none;
	}
	.mobile-nav a.active {
		color: var(--text);
		background: var(--bg-elev);
	}
	@media (max-width: 760px) {
		.desktop-nav {
			display: none;
		}
		.menu-btn {
			display: inline-flex;
		}
		.mobile-nav {
			display: flex;
		}
		.github-btn {
			display: none;
		}
	}
</style>
