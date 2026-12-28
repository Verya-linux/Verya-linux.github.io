<script lang="ts">
	import { resolve } from '$app/paths';
	import { i18n } from '#lib/i18n.svelte.ts';
	import { reveal } from '#lib/actions.ts';
	import Icon from '#lib/components/Icon.svelte';
	import CodeBlock from '#lib/components/CodeBlock.svelte';

	const REPO_URL = 'https://veyra-repo.studio-nosa.live';
	const BUILDER_URL = 'https://github.com/Verya-linux/Veyra-Builder';

	const copy = $derived(
		i18n.locale === 'ja'
			? {
					eyebrow: 'DEVELOPERS',
					title: '開発者ガイド',
					lead: 'Veyra 向けのパッケージを .vapp と .vapply の両形式でビルドするための最小限の手順。',
					toc: 'このページの内容',
					sections: {
						setup: 'セットアップ',
						vapp: '.vapp をビルドする',
						vapply: '.vapply をビルドする',
						sign: '署名する',
						publish: '公開する'
					},
					setup: {
						p1: '開発者向けのビルドツール Veyra-Builder をインストールします。',
						p2: 'ソースからビルドする場合:',
						p3: '成果物をインストール・実行するには veyr CLI も必要です。',
						installLink: 'インストールガイド',
						docsLink: 'ドキュメント'
					},
					vapp: {
						p: '.vapp はインストールせずに直接実行できる単一ファイルです。既定のパッケージ種別です。',
						step1: '1. プロジェクトを作成する',
						step1p: 'my-app/veyra.toml が初期設定付きで作成されます。',
						step2: '2. ファイルを配置する',
						step2p: '実行ファイルは my-app/bin/、データは my-app/share/ に置きます。既定の [build] セクションは bin/** と share/** を含みます。',
						step3: '3. プロジェクトを検証する',
						step4: '4. パッケージをビルドする',
						step4p: '出力は vapp.json、マニフェスト、レイヤー、チェックサムを含む TAR + Zstandard アーカイブです。',
						step5: '5. 実行する',
						step5p: '既定では Sandbox モードで実行されます。既定の分離プロファイルなしで実行するには --mode portable を指定します。'
					},
					vapply: {
						p: '.vapply は Veyra の管理下にインストールされ、更新・ロールバック・デスクトップ統合に対応します。内部フォーマットは .vapp と同じで、パッケージ種別だけが異なります。',
						step1: '1. パッケージ種別を設定する',
						step1p: 'veyra.toml に記述します。',
						step1p2: 'コマンドラインで --kind installable を指定して上書きすることもできます。',
						step2: '2. パッケージをビルドする',
						step3: '3. インストールする',
						step3p: '署名のないパッケージには --allow-unsigned が必要です。署名済みパッケージは不要です。',
						step4: '4. 検証と削除',
						convertTitle: '形式を変換する',
						convertP: '内容を再ビルドせずに形式を変換できます。'
					},
					sign: {
						p: 'パッケージは Ed25519 で署名されます。32 バイトの署名鍵を 16 進数で、直接またはファイルから指定します。',
						p2: '署名は、パッケージの識別子・ディスクリプタのダイジェスト・チェックサムのダイジェスト・各ファイルのダイジェストを含む正規化 JSON ステートメント（RFC 8785 JCS）を対象とします。'
					},
					publish: {
						p: 'リポジトリのサイトでアカウントを作成し、パッケージを申請して管理者の確認を待ちます。申請は 3 段階で進みます。',
						stages: [
							['申請中', '申請済み。自動チェックが失敗または未完了。'],
							['自動承認（リポジトリ管理者未確認）', '自動チェックを通過。'],
							['確定承認済み（リポジトリ管理者確認済み）', '管理者が確認し公開。']
						],
						p2: '自動チェックは VAPP アーカイブ、チェックサム、マニフェストの整合性、パッケージが署名されているかを検証します。',
						repoLabel: 'リポジトリ:',
						docsLink: 'ドキュメントに戻る'
					}
				}
			: {
					eyebrow: 'DEVELOPERS',
					title: 'Developer Guide',
					lead: 'The minimum needed to build Veyra packages in both forms: the portable .vapp and the installable .vapply.',
					toc: 'On this page',
					sections: {
						setup: 'Setup',
						vapp: 'Build a .vapp',
						vapply: 'Build a .vapply',
						sign: 'Sign a package',
						publish: 'Publish'
					},
					setup: {
						p1: 'Install Veyra-Builder, the developer-facing build tool:',
						p2: 'Or build it from source:',
						p3: 'You also need the veyr CLI to install and run the result.',
						installLink: 'Installation guide',
						docsLink: 'Documentation'
					},
					vapp: {
						p: 'A .vapp is a single file that can be run directly without installation. It is the default package kind.',
						step1: '1. Create a project',
						step1p: 'This creates my-app/veyra.toml with a starter configuration.',
						step2: '2. Add your files',
						step2p: 'Place the executable under my-app/bin/ and any data under my-app/share/. The default [build] section includes bin/** and share/**.',
						step3: '3. Validate the project',
						step4: '4. Build the package',
						step4p: 'The output is a TAR + Zstandard archive containing vapp.json, the manifest, the layer, and checksums.',
						step5: '5. Run it',
						step5p: 'By default the package runs in Sandbox mode. Use --mode portable to run it without the default isolation profile.'
					},
					vapply: {
						p: 'A .vapply is installed under Veyra management and supports updates, rollback, and desktop integration. It uses the same internal format as .vapp; only the package kind differs.',
						step1: '1. Set the package kind',
						step1p: 'In veyra.toml:',
						step1p2: 'Or override it on the command line with --kind installable.',
						step2: '2. Build the package',
						step3: '3. Install it',
						step3p: '--allow-unsigned is required for an unsigned package. Signed packages install without it.',
						step4: '4. Verify and remove',
						convertTitle: 'Convert between forms',
						convertP: 'A package can be converted without rebuilding its content:'
					},
					sign: {
						p: 'Packages are signed with Ed25519. Provide a 32-byte signing key in hex, either inline or from a file:',
						p2: 'The signature covers a canonical JSON statement (RFC 8785 JCS) containing the package identity, the descriptor digest, the checksums digest, and the file digests.'
					},
					publish: {
						p: 'Create an account on the repository website, submit the package, and wait for the administrator to confirm it. Submissions move through three stages:',
						stages: [
							['Pending', 'Submitted; automatic checks failed or are incomplete.'],
							['Auto-approved (awaiting repository administrator)', 'Automatic checks passed.'],
							['Confirmed (repository administrator verified)', 'Confirmed and published.']
						],
						p2: 'Automatic checks verify the VAPP archive, checksums, manifest identity, and that the package is signed.',
						repoLabel: 'Repository:',
						docsLink: 'Back to documentation'
					}
				}
	);

	const setupInstall = `cargo install --git ${BUILDER_URL}`;
	const setupSource = `git clone ${BUILDER_URL}
cd Veyra-Builder
cargo build --release`;
	const initCode = `veyra-builder init ./my-app \\
  --id org.example.MyApp \\
  --name "My App" \\
  --version 0.1.0 \\
  --entrypoint bin/my-app`;
	const checkCode = `veyra-builder check ./my-app`;
	const buildVapp = `veyra-builder build ./my-app --output my-app.vapp`;
	const runVapp = `veyr run ./my-app.vapp`;
	const tomlKind = `[package]
id = "org.example.MyApp"
name = "My App"
version = "1.0.0"
kind = "installable"`;
	const buildVapply = `veyra-builder build ./my-app --kind installable --output my-app.vapply`;
	const installVapply = `veyr install ./my-app.vapply --allow-unsigned`;
	const verifyRemove = `veyr list
veyr verify org.example.MyApp
veyr remove org.example.MyApp`;
	const convertCode = `veyr convert my-app.vapp --to installable --output my-app.vapply
veyr convert my-app.vapply --to portable --output my-app.vapp`;
	const signCode = `veyra-builder keygen --key-file ./key.hex --public-file ./key.pub.hex

veyra-builder build ./my-app \\
  --kind installable \\
  --key-file ./key.hex \\
  --key-id my-key \\
  --output my-app.vapply`;
</script>

<svelte:head>
	<title>{copy.title} — Veyra</title>
</svelte:head>

<section class="page-hero">
	<div class="container">
		<span class="eyebrow">{copy.eyebrow}</span>
		<h1>{copy.title}</h1>
		<p class="lead">{copy.lead}</p>
	</div>
</section>

<div class="container docs-layout">
	<aside class="docs-nav" aria-label={copy.toc}>
		<h4>{copy.toc}</h4>
		<a href="#setup">{copy.sections.setup}</a>
		<a href="#vapp">{copy.sections.vapp}</a>
		<a href="#vapply">{copy.sections.vapply}</a>
		<a href="#sign">{copy.sections.sign}</a>
		<a href="#publish">{copy.sections.publish}</a>
	</aside>

	<article class="docs-content">
		<!-- Setup -->
		<section id="setup" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.setup}</h2>
			<p>{copy.setup.p1}</p>
			<CodeBlock code={setupInstall} label="shell" />
			<p>{copy.setup.p2}</p>
			<CodeBlock code={setupSource} label="shell" />
			<p>
				{copy.setup.p3}
				<a href={`${resolve('/docs')}#install`}>{copy.setup.installLink}</a>.
			</p>
		</section>

		<!-- .vapp -->
		<section id="vapp" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.vapp}</h2>
			<p>{copy.vapp.p}</p>

			<h3>{copy.vapp.step1}</h3>
			<CodeBlock code={initCode} label="shell" />
			<p>{copy.vapp.step1p}</p>

			<h3>{copy.vapp.step2}</h3>
			<p>{copy.vapp.step2p}</p>

			<h3>{copy.vapp.step3}</h3>
			<CodeBlock code={checkCode} label="shell" />

			<h3>{copy.vapp.step4}</h3>
			<CodeBlock code={buildVapp} label="shell" />
			<p>{copy.vapp.step4p}</p>

			<h3>{copy.vapp.step5}</h3>
			<CodeBlock code={runVapp} label="shell" />
			<p>{copy.vapp.step5p}</p>
		</section>

		<!-- .vapply -->
		<section id="vapply" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.vapply}</h2>
			<p>{copy.vapply.p}</p>

			<h3>{copy.vapply.step1}</h3>
			<p>{copy.vapply.step1p}</p>
			<CodeBlock code={tomlKind} label="toml" />
			<p>{copy.vapply.step1p2}</p>

			<h3>{copy.vapply.step2}</h3>
			<CodeBlock code={buildVapply} label="shell" />

			<h3>{copy.vapply.step3}</h3>
			<CodeBlock code={installVapply} label="shell" />
			<p>{copy.vapply.step3p}</p>

			<h3>{copy.vapply.step4}</h3>
			<CodeBlock code={verifyRemove} label="shell" />

			<h3>{copy.vapply.convertTitle}</h3>
			<p>{copy.vapply.convertP}</p>
			<CodeBlock code={convertCode} label="shell" />
		</section>

		<!-- Sign -->
		<section id="sign" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.sign}</h2>
			<p>{copy.sign.p}</p>
			<CodeBlock code={signCode} label="shell" />
			<p>{copy.sign.p2}</p>
		</section>

		<!-- Publish -->
		<section id="publish" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.publish}</h2>
			<p>{copy.publish.p}</p>
			<ol class="stages">
				{#each copy.publish.stages as stage (stage[0])}
					<li>
						<strong>{stage[0]}</strong> — {stage[1]}
					</li>
				{/each}
			</ol>
			<p>{copy.publish.p2}</p>
			<p>
				{copy.publish.repoLabel}
				<a href={REPO_URL} target="_blank" rel="noopener">{REPO_URL}</a>
			</p>
			<a class="link-arrow" href={resolve('/docs')}>
				<Icon name="arrow-right" size={14} /> {copy.publish.docsLink}
			</a>
		</section>
	</article>
</div>

<style>
	.docs-layout {
		display: grid;
		grid-template-columns: 220px 1fr;
		gap: 40px;
		padding-top: 24px;
		padding-bottom: 80px;
	}
	.docs-nav {
		position: sticky;
		top: 88px;
		align-self: start;
		display: flex;
		flex-direction: column;
		gap: 8px;
	}
	.docs-nav h4 {
		margin: 0 0 4px;
		font-size: 11px;
		font-weight: 750;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--muted);
	}
	.docs-nav a {
		color: var(--muted);
		font-size: 13.5px;
		font-weight: 600;
		text-decoration: none;
		transition: color 0.18s ease;
	}
	.docs-nav a:hover {
		color: var(--accent-3);
	}

	.docs-content {
		min-width: 0;
	}
	.doc-section {
		padding: 8px 0 44px;
		border-bottom: 1px solid var(--border-soft);
		margin-bottom: 36px;
	}
	.doc-section:last-child {
		border-bottom: none;
	}
	.doc-section h2 {
		font-size: clamp(1.6rem, 3vw, 2.1rem);
		margin-bottom: 16px;
		letter-spacing: -0.035em;
	}
	.doc-section h3 {
		font-size: 16px;
		margin: 26px 0 10px;
	}
	.doc-section p,
	.doc-section li {
		color: var(--text-soft);
		font-size: 14.5px;
		line-height: 1.8;
	}
	.doc-section p {
		margin-bottom: 12px;
	}
	.doc-section ol {
		margin: 0 0 12px;
		padding-left: 22px;
	}
	.doc-section li {
		margin: 6px 0;
	}
	.stages li {
		margin: 9px 0;
	}
	.stages strong {
		color: var(--text);
	}

	@media (max-width: 860px) {
		.docs-layout {
			grid-template-columns: 1fr;
			gap: 20px;
		}
		.docs-nav {
			position: static;
			flex-direction: row;
			flex-wrap: wrap;
			gap: 14px;
			padding: 12px 14px;
			border: 1px solid var(--border);
			border-radius: 12px;
			background: var(--bg-elev);
		}
		.docs-nav h4 {
			display: none;
		}
	}
</style>
