<script lang="ts">
	import { resolve } from '$app/paths';
	import { i18n } from '#lib/i18n.svelte.ts';
	import { reveal } from '#lib/actions.ts';
	import Icon from '#lib/components/Icon.svelte';
	import SectionHeading from '#lib/components/SectionHeading.svelte';
	import CodeBlock from '#lib/components/CodeBlock.svelte';

	const GITHUB_URL = 'https://github.com/Verya-linux/Veyra';
	const REPO_URL = 'https://veyra-repo.studio-nosa.live';

	const copy = $derived(
		i18n.locale === 'ja'
			? {
					hero: {
						kicker: 'UNIVERSAL LINUX APPLICATION RUNTIME',
						titleTop: '一度ビルドすれば、',
						titleBottom: 'どこでも動く。',
						lead: 'Veyra は、Linux 向けのユニバーサルでポータブル、そして安全なアプリケーション配布システムです。ディストリビューションごとのパッケージ管理やライブラリのバージョンに依存せず、アプリケーションのパッケージ化・配布・検証・インストール・実行を標準化します。',
						docs: 'ドキュメントを読む',
						github: 'GitHub で見る',
						developers: '開発者ガイド',
						meta: ['Apache-2.0', 'Rust', '常駐デーモン不要']
					},
					stats: [
						{ value: '2', label: 'パッケージ形式', note: '.vapp（ポータブル） / .vapply（インストーラブル）' },
						{ value: 'S0–S4', label: 'セキュリティ状態', note: 'ホストの機構を検査して明示的に報告' },
						{ value: '0', label: '必須の常駐デーモン', note: 'CLI は処理を終えると終了する短命なプロセス' },
						{ value: 'TUF', label: 'リポジトリ信頼', note: 'OCI Image Layout + Ed25519 署名' }
					],
					what: {
						eyebrow: 'WHAT IS VEYRA',
						title: 'Linux アプリケーション配布の 5 つの課題を、ひとつの仕組みで。',
						desc: 'Veyra は単なる Flatpak の代替ではありません。Linux アプリケーションの配布・依存関係・実行環境を統一する独立したプラットフォームです。',
						items: [
							{
								icon: 'package' as const,
								title: '単一のパッケージ形式',
								desc: 'ディストリビューションごとに異なるパッケージ形式を、VAPP という共通の形式とマニフェストモデルに統一します。'
							},
							{
								icon: 'layers' as const,
								title: '共有 Runtime',
								desc: '独自 ABI を持つ共有・バージョン管理された Runtime がユーザーランドを提供し、アプリケーションはホストのライブラリに依存しません。'
							},
							{
								icon: 'shield' as const,
								title: '標準でサンドボックス',
								desc: '分離が標準の実行モードです。権限は明示的で人間に読みやすく、利用できない機構を黙って無視することはありません。'
							},
							{
								icon: 'zap' as const,
								title: '常駐デーモン不要',
								desc: 'インストール・実行・削除に常駐デーモンを必要としません。CLI は短命なプロセスとして動作します。'
							},
							{
								icon: 'refresh' as const,
								title: 'ユーザーが管理する更新',
								desc: '自動化は可能ですが強制しません。既定は通知のみで、更新はアトミックに適用され、ロールバックできます。'
							},
							{
								icon: 'cloud' as const,
								title: 'オープンな配布',
								desc: '特定の企業・ストア・サーバーを利用条件にしません。誰でもリポジトリを運営でき、信頼は TUF と Ed25519 署名に基づきます。'
							}
						]
					},
					formats: {
						eyebrow: 'PACKAGE FORMATS',
						title: '2 つの配布形態、1 つの内部フォーマット。',
						desc: 'どちらの形式も同じ内部構造を持ちます。.vapp はアプリケーションの内容を再ビルドせずに .vapply へ変換できます。',
						portable: {
							tag: '.vapp',
							title: 'ポータブルパッケージ',
							desc: 'ダウンロードしてそのまま実行。リムーバブルメディアで持ち運べます。インストール不要。Sandbox / Portable の両モードで実行できます。',
							code: 'veyr run ./editor.vapp'
						},
						installable: {
							tag: '.vapply',
							title: 'インストーラブルパッケージ',
							desc: 'Veyra の管理下にインストール。更新・ロールバック・依存関係管理・デスクトップ統合に対応します。',
							code: 'veyr install ./editor.vapply'
						}
					},
					start: {
						eyebrow: 'GET STARTED',
						title: 'はじめる',
						users: {
							title: 'ユーザー向け',
							desc: '公式リポジトリを追加し、アプリケーションを検索してインストールします。',
							link: 'インストールガイド'
						},
						devs: {
							title: '開発者向け',
							desc: 'プロジェクトを作成し、パッケージをビルドして公開します。',
							link: '開発者ガイド'
						}
					}
				}
			: {
					hero: {
						kicker: 'UNIVERSAL LINUX APPLICATION RUNTIME',
						titleTop: 'Build once.',
						titleBottom: 'Run anywhere.',
						lead: 'Veyra is a universal, portable, and secure application distribution system for Linux. It standardizes how Linux applications are packaged, distributed, verified, installed, and executed — independent of the host distribution\u2019s package manager and library versions.',
						docs: 'Read the docs',
						github: 'View on GitHub',
						developers: 'Developer guide',
						meta: ['Apache-2.0', 'Rust', 'No mandatory daemon']
					},
					stats: [
						{ value: '2', label: 'Package forms', note: '.vapp (portable) / .vapply (installable)' },
						{ value: 'S0–S4', label: 'Security state', note: 'Host mechanisms inspected and reported explicitly' },
						{ value: '0', label: 'Mandatory daemons', note: 'The CLI is a short-lived process that does its work and exits' },
						{ value: 'TUF', label: 'Repository trust', note: 'OCI Image Layout + Ed25519 signatures' }
					],
					what: {
						eyebrow: 'WHAT IS VEYRA',
						title: 'Five problems in Linux application distribution. One system.',
						desc: 'Veyra is not a Flatpak replacement. It is an independent platform that unifies packaging, dependencies, and execution for Linux applications.',
						items: [
							{
								icon: 'package' as const,
								title: 'One package format',
								desc: 'Every distribution has its own package format. Veyra defines VAPP — one package format and one manifest model for all Linux distributions.'
							},
							{
								icon: 'layers' as const,
								title: 'Shared Runtime',
								desc: 'A shared, versioned Runtime with its own ABI provides the userland, so applications do not depend on the host\u2019s libraries.'
							},
							{
								icon: 'shield' as const,
								title: 'Sandbox by default',
								desc: 'Isolation is the default execution mode. Permissions are explicit, human-readable, and user-managed; unavailable mechanisms are never silently ignored.'
							},
							{
								icon: 'zap' as const,
								title: 'No mandatory daemon',
								desc: 'Installing, running, and removing applications never requires a resident daemon. The CLI is a short-lived process.'
							},
							{
								icon: 'refresh' as const,
								title: 'User-controlled updates',
								desc: 'Automation is available but never forced. The default is notification; updates are atomic and can be rolled back.'
							},
							{
								icon: 'cloud' as const,
								title: 'Open distribution',
								desc: 'No single company, store, or server is a condition of use. Anyone may operate a repository; trust is anchored in TUF and Ed25519 signatures.'
							}
						]
					},
					formats: {
						eyebrow: 'PACKAGE FORMATS',
						title: 'Two package forms, one internal format.',
						desc: 'Both forms share one internal format. A .vapp can be converted to a .vapply without rebuilding the application content.',
						portable: {
							tag: '.vapp',
							title: 'Portable Package',
							desc: 'Download and run directly. Carry it on removable media. No installation required. Runs in Sandbox or Portable mode.',
							code: 'veyr run ./editor.vapp'
						},
						installable: {
							tag: '.vapply',
							title: 'Installable Package',
							desc: 'Install under Veyra management. Updates, rollback, dependency management, and desktop integration.',
							code: 'veyr install ./editor.vapply'
						}
					},
					start: {
						eyebrow: 'GET STARTED',
						title: 'Get started',
						users: {
							title: 'For users',
							desc: 'Add the official repository, search for an application, and install it.',
							link: 'Installation guide'
						},
						devs: {
							title: 'For developers',
							desc: 'Create a project, build a package, and publish it.',
							link: 'Developer guide'
						}
					}
				}
	);
</script>

<svelte:head>
	<title>Veyra — Universal Linux Application Runtime</title>
</svelte:head>

<!-- Hero -->
<section class="hero">
	<div class="container hero-inner">
		<span class="eyebrow">{copy.hero.kicker}</span>
		<h1>
			<span class="gradient-text">{copy.hero.titleTop}</span><br />
			{copy.hero.titleBottom}
		</h1>
		<p class="lead hero-lead">{copy.hero.lead}</p>
		<div class="hero-actions">
			<a class="btn btn-primary btn-lg" href={resolve('/docs')}>
				<Icon name="book" size={17} />
				{copy.hero.docs}
			</a>
			<a class="btn btn-ghost btn-lg" href={GITHUB_URL} target="_blank" rel="noopener">
				<Icon name="github" size={17} />
				{copy.hero.github}
			</a>
			<a class="btn btn-soft btn-lg" href={resolve('/developers')}>
				<Icon name="code" size={17} />
				{copy.hero.developers}
			</a>
		</div>
		<div class="hero-meta">
			{#each copy.hero.meta as item (item)}
				<span class="pill">{item}</span>
			{/each}
		</div>
	</div>
</section>

<!-- Stats -->
<section class="section-tight">
	<div class="container">
		<div class="stats-grid">
			{#each copy.stats as stat, i (stat.label)}
				<div class="stat card" {@attach reveal({ delay: i * 60 })}>
					<span class="stat-value gradient-text">{stat.value}</span>
					<span class="stat-label">{stat.label}</span>
					<span class="stat-note">{stat.note}</span>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- What is Veyra -->
<section class="section">
	<div class="container">
		<SectionHeading
			eyebrow={copy.what.eyebrow}
			title={copy.what.title}
			description={copy.what.desc}
		/>
		<div class="feature-grid">
			{#each copy.what.items as item, i (item.title)}
				<article class="feature card" {@attach reveal({ delay: i * 50 })}>
					<span class="feature-icon"><Icon name={item.icon} size={20} /></span>
					<h3>{item.title}</h3>
					<p>{item.desc}</p>
				</article>
			{/each}
		</div>
	</div>
</section>

<!-- Package formats -->
<section class="section section-alt">
	<div class="container">
		<SectionHeading
			eyebrow={copy.formats.eyebrow}
			title={copy.formats.title}
			description={copy.formats.desc}
		/>
		<div class="format-grid">
			<article class="format card" {@attach reveal()}>
				<span class="format-tag">{copy.formats.portable.tag}</span>
				<h3>{copy.formats.portable.title}</h3>
				<p>{copy.formats.portable.desc}</p>
				<CodeBlock code={copy.formats.portable.code} label="shell" />
			</article>
			<article class="format card" {@attach reveal({ delay: 80 })}>
				<span class="format-tag">{copy.formats.installable.tag}</span>
				<h3>{copy.formats.installable.title}</h3>
				<p>{copy.formats.installable.desc}</p>
				<CodeBlock code={copy.formats.installable.code} label="shell" />
			</article>
		</div>
	</div>
</section>

<!-- Get started -->
<section class="section">
	<div class="container">
		<SectionHeading eyebrow={copy.start.eyebrow} title={copy.start.title} />
		<div class="start-grid">
			<article class="start card" {@attach reveal()}>
				<h3><Icon name="download" size={18} /> {copy.start.users.title}</h3>
				<p>{copy.start.users.desc}</p>
				<CodeBlock
					code={`veyr repo add ${REPO_URL} --yes\nveyr search editor\nveyr install org.example.Editor`}
					label="shell"
				/>
				<a class="link-arrow" href={`${resolve('/docs')}#install`}>
					{copy.start.users.link} <Icon name="arrow-right" size={14} />
				</a>
			</article>
			<article class="start card" {@attach reveal({ delay: 80 })}>
				<h3><Icon name="code" size={18} /> {copy.start.devs.title}</h3>
				<p>{copy.start.devs.desc}</p>
				<CodeBlock
					code={`veyra-builder init ./my-app --id org.example.MyApp --name "My App"\nveyra-builder build ./my-app --kind installable --output my-app.vapply`}
					label="shell"
				/>
				<a class="link-arrow" href={resolve('/developers')}>
					{copy.start.devs.link} <Icon name="arrow-right" size={14} />
				</a>
			</article>
		</div>
	</div>
</section>

<style>
	.hero {
		position: relative;
		padding: 96px 0 56px;
		overflow: hidden;
	}
	.hero::before {
		content: '';
		position: absolute;
		left: 50%;
		top: -200px;
		width: 820px;
		height: 480px;
		transform: translateX(-50%);
		background: radial-gradient(ellipse, color-mix(in srgb, var(--accent-2) 20%, transparent), transparent 68%);
		pointer-events: none;
	}
	.hero-inner {
		position: relative;
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
	}
	.hero h1 {
		margin: 18px 0 0;
		font-size: clamp(2.6rem, 6.4vw, 4.6rem);
		line-height: 1.05;
		letter-spacing: -0.05em;
		text-wrap: balance;
	}
	.hero-lead {
		max-width: 720px;
		margin-top: 22px;
		font-size: 1.05rem;
	}
	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 12px;
		margin-top: 32px;
	}
	.hero-meta {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 8px;
		margin-top: 26px;
	}

	.stats-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 14px;
	}
	.stat {
		display: flex;
		flex-direction: column;
		gap: 4px;
		padding: 20px 20px 18px;
	}
	.stat-value {
		font-size: 1.9rem;
		font-weight: 800;
		letter-spacing: -0.04em;
		line-height: 1.1;
	}
	.stat-label {
		font-size: 13px;
		font-weight: 700;
		color: var(--text);
	}
	.stat-note {
		font-size: 12px;
		color: var(--muted);
		line-height: 1.5;
	}

	.feature-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 16px;
	}
	.feature {
		padding: 24px;
		transition:
			transform 0.2s ease,
			border-color 0.2s ease;
	}
	.feature:hover {
		transform: translateY(-3px);
		border-color: color-mix(in srgb, var(--accent-2) 40%, var(--border));
	}
	.feature-icon {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 42px;
		height: 42px;
		margin-bottom: 14px;
		border-radius: 12px;
		color: var(--accent-3);
		background: color-mix(in srgb, var(--accent-2) 12%, transparent);
		border: 1px solid color-mix(in srgb, var(--accent-2) 22%, transparent);
	}
	.feature h3 {
		font-size: 16px;
		margin-bottom: 8px;
	}
	.feature p {
		color: var(--muted);
		font-size: 13.5px;
		line-height: 1.7;
	}

	.section-alt {
		border-top: 1px solid var(--border-soft);
		border-bottom: 1px solid var(--border-soft);
		background: color-mix(in srgb, var(--bg-soft) 60%, transparent);
	}
	.format-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 16px;
	}
	.format {
		padding: 26px;
	}
	.format-tag {
		display: inline-block;
		margin-bottom: 12px;
		padding: 3px 9px;
		border-radius: 7px;
		font-family: var(--font-mono);
		font-size: 12px;
		font-weight: 700;
		color: var(--accent-3);
		background: color-mix(in srgb, var(--accent-2) 12%, transparent);
	}
	.format h3 {
		font-size: 18px;
		margin-bottom: 8px;
	}
	.format p {
		color: var(--muted);
		font-size: 13.5px;
		line-height: 1.7;
		margin-bottom: 16px;
	}

	.start-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 16px;
	}
	.start {
		display: flex;
		flex-direction: column;
		gap: 12px;
		padding: 26px;
	}
	.start h3 {
		display: flex;
		align-items: center;
		gap: 8px;
		font-size: 17px;
	}
	.start p {
		color: var(--muted);
		font-size: 13.5px;
	}

	@media (max-width: 960px) {
		.stats-grid {
			grid-template-columns: repeat(2, 1fr);
		}
		.feature-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}
	@media (max-width: 760px) {
		.hero {
			padding: 64px 0 40px;
		}
		.stats-grid,
		.feature-grid,
		.format-grid,
		.start-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
