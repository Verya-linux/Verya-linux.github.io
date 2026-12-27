<script lang="ts">
	import { resolve } from '$app/paths';
	import { i18n } from '#lib/i18n.svelte.ts';
	import Logo from './Logo.svelte';
	import Icon from './Icon.svelte';

	const GITHUB_URL = 'https://github.com/Verya-linux/Veyra';
	const REPO_URL = 'https://veyra-repo.studio-nosa.live';

	const copy = $derived(
		i18n.locale === 'ja'
			? {
					tagline: '一度ビルドすれば、どこでも動く。Linux アプリケーションのためのユニバーサルな配布基盤。',
					product: 'プロダクト',
					developers: '開発者',
					project: 'プロジェクト',
					home: 'ホーム',
					docs: 'ドキュメント',
					developersLink: '開発者ガイド',
					repository: '公式リポジトリ',
					builder: 'Veyra-Builder',
					github: 'GitHub',
					license: 'Apache-2.0 ライセンス',
					rights: 'Veyra contributors. Apache-2.0 で公開されています。',
					note: 'オープンソース・広告なし・追跡なし'
				}
			: {
					tagline: 'Build once. Run anywhere. A universal distribution foundation for Linux applications.',
					product: 'Product',
					developers: 'Developers',
					project: 'Project',
					home: 'Home',
					docs: 'Documentation',
					developersLink: 'Developer guide',
					repository: 'Official repository',
					builder: 'Veyra-Builder',
					github: 'GitHub',
					license: 'Apache-2.0 license',
					rights: 'Veyra contributors. Released under Apache-2.0.',
					note: 'Open source · No ads · No tracking'
				}
	);
</script>

<footer class="site-footer">
	<div class="container footer-grid">
		<div class="footer-brand">
			<a class="footer-logo" href={resolve('/')}>
				<Logo size={30} />
				<span>Veyra</span>
			</a>
			<p>{copy.tagline}</p>
			<span class="pill"><span class="dot-live"></span>{copy.note}</span>
		</div>

		<div class="footer-col">
			<h4>{copy.product}</h4>
			<a href={resolve('/')}>{copy.home}</a>
			<a href={resolve('/docs')}>{copy.docs}</a>
			<a href={resolve('/developers')}>{copy.developersLink}</a>
		</div>

		<div class="footer-col">
			<h4>{copy.project}</h4>
			<a href={GITHUB_URL} target="_blank" rel="noopener">
				<Icon name="github" size={14} /> {copy.github}
			</a>
			<a href={REPO_URL} target="_blank" rel="noopener">
				<Icon name="package" size={14} /> {copy.repository}
			</a>
			<a href="https://github.com/Verya-linux/Veyra-Builder" target="_blank" rel="noopener">
				<Icon name="box" size={14} /> {copy.builder}
			</a>
		</div>
	</div>

	<div class="container footer-bottom">
		<span>{copy.rights}</span>
		<span>{copy.license}</span>
	</div>
</footer>

<style>
	.site-footer {
		position: relative;
		z-index: 1;
		margin-top: 40px;
		border-top: 1px solid var(--border-soft);
		background: color-mix(in srgb, var(--bg-soft) 70%, transparent);
	}
	.footer-grid {
		display: grid;
		grid-template-columns: 1.6fr 1fr 1fr;
		gap: 32px;
		padding: 48px 24px 28px;
	}
	.footer-brand p {
		margin: 14px 0;
		max-width: 360px;
		color: var(--muted);
		font-size: 13.5px;
		line-height: 1.7;
	}
	.footer-logo {
		display: inline-flex;
		align-items: center;
		gap: 10px;
		color: var(--text);
		font-size: 18px;
		font-weight: 800;
		text-decoration: none;
	}
	.footer-col {
		display: flex;
		flex-direction: column;
		gap: 9px;
	}
	.footer-col h4 {
		margin: 0 0 4px;
		font-size: 11px;
		font-weight: 750;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--muted);
	}
	.footer-col a {
		display: inline-flex;
		align-items: center;
		gap: 7px;
		color: var(--text-soft);
		font-size: 13.5px;
		text-decoration: none;
		transition: color 0.18s ease;
	}
	.footer-col a:hover {
		color: var(--accent-3);
	}
	.footer-bottom {
		display: flex;
		justify-content: space-between;
		flex-wrap: wrap;
		gap: 10px;
		padding: 18px 24px 26px;
		border-top: 1px solid var(--border-soft);
		color: var(--muted);
		font-size: 12px;
	}
	@media (max-width: 760px) {
		.footer-grid {
			grid-template-columns: 1fr;
			gap: 26px;
			padding: 36px 18px 22px;
		}
		.footer-bottom {
			padding: 16px 18px 22px;
		}
	}
</style>
