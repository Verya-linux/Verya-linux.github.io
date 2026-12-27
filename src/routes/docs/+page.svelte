<script lang="ts">
	import { i18n } from '#lib/i18n.svelte.ts';
	import { reveal } from '#lib/actions.ts';
	import Icon from '#lib/components/Icon.svelte';
	import CodeBlock from '#lib/components/CodeBlock.svelte';

	const REPO_URL = 'https://veyra-repo.studio-nosa.live';

	const copy = $derived(
		i18n.locale === 'ja'
			? {
					eyebrow: 'DOCUMENTATION',
					title: 'Veyra ドキュメント',
					lead: 'Veyra の概要、フィロソフィー、既存方式との比較、Linux ディストリビューションへの導入方法。',
					toc: 'このページの内容',
					sections: {
						overview: '概要',
						philosophy: 'フィロソフィー',
						comparison: '比較',
						install: '導入方法'
					},
					overview: {
						p1: 'Veyra は、Linux 向けのユニバーサルなアプリケーション配布・ランタイムシステムです。ディストリビューションごとのパッケージ管理やライブラリのバージョンに依存せず、アプリケーションのパッケージ化・配布・検証・インストール・実行を標準化します。',
						p2: 'Veyra は、Linux アプリケーション配布における 5 つの課題を解決します。',
						tableHead: ['課題', 'Veyra の対応'],
						rows: [
							['ディストリビューションごとにパッケージ形式が異なる', '単一のパッケージ形式（VAPP）と単一のマニフェストモデル'],
							['ホストごとにシステムライブラリのバージョンが異なる', '独自 ABI を持つ共有・バージョン管理された Runtime'],
							['アプリケーションの依存関係がホストに左右される', 'Runtime がユーザーランドを提供し、ホストはカーネルとデバイスインターフェースのみを提供'],
							['配布形式ごとに更新・セキュリティモデルが異なる', 'コンテンツアドレスストレージ、アトミックデプロイ、TUF ベースのリポジトリ'],
							['開発者が複数の形式を用意する必要がある', '一度のビルドで、対応するすべてのディストリビューションに配布']
						],
						note: 'ユニバーサルは設計目標であり、保証ではありません。Veyra は共通の仕様と互換性レイヤーによって幅広い Linux 環境を対象とし、機能ごとの互換性を明示的に報告します。',
						archTitle: 'アーキテクチャの概要',
						arch: [
							['パッケージ・マニフェスト層', 'VAPP コンテナ、JSON マニフェスト、依存解決、署名。'],
							['Runtime 層', '独自 ABI を持つ、共有・バージョン管理・モジュール構成の Runtime。'],
							['実行層', 'Sandbox（Bubblewrap、名前空間、Seccomp、Landlock、cgroups v2、ポータル）と Portable エンジン。'],
							['ホスト統合', 'Wayland、X11、PipeWire、D-Bus、GPU、ファイルシステム、ポータル。'],
							['ストレージ', 'コンテンツアドレスオブジェクト、不変デプロイ、アトミック切替、ロールバック、ガベージコレクション。'],
							['リポジトリ', 'OCI Image Layout、TUF メタデータ、Ed25519 署名。']
						]
					},
					philosophy: {
						quote: 'Freedom without Friction.',
						quoteSub: 'Universal. Portable. Independent.',
						p1: 'Veyra は Flatpak・AppImage・Snap の機能を足し合わせたシステムではありません。3 つの方式が評価されている部分だけを取り入れ、ユーザーや開発者から不満を持たれている設計を意図的に避けています。既存方式の寄せ集めではなく、それらの問題点を解決する新しい Linux アプリケーション配布基盤です。',
						principlesTitle: '設計原則',
						principles: [
							['常駐デーモン不要', 'アプリケーションのインストール・実行・削除に常駐デーモンを必須としません。'],
							['中央集権ストアへの依存なし', '特定の企業・ストア・サーバーを利用条件にしません。'],
							['ユーザーが管理する更新', '自動化は可能ですが強制しません。既定は通知のみです。'],
							['共有 Runtime 優先', 'Runtime をアプリケーション間で共有し、依存ライブラリの重複を削減します。'],
							['ポータブル設計', '単一ファイル配布とオフライン実行を第一級の機能とします。'],
							['標準でサンドボックス', '分離を標準とし、他のモードは明示的な選択とします。'],
							['透明な権限', '権限を人間に読みやすく表示し、ユーザーが管理できるようにします。'],
							['ネイティブなデスクトップ統合', 'Wayland、XDG、D-Bus、PipeWire などの既存標準を優先します。'],
							['不要な重複の排除', 'コンテンツアドレス方式により、同じデータを二重に保存しません。'],
							['オープンな配布', '開発者・組織・コミュニティが自由にリポジトリを運営できます。']
						],
						tradeoffTitle: '中心にあるトレードオフ',
						tradeoff: 'Veyra は「セキュリティのために利便性を犠牲にする」システムにも、「利便性のためにセキュリティを犠牲にする」システムにもしません。サンドボックスを標準としつつ、アプリケーションが正当に必要とするホスト機能は、明示的で検査可能な権限と標準的なデスクトップインターフェースを通じて利用できます。ユーザーが更新を管理し、開発者は自由に配布でき、特定の企業やディストリビューションに依存しません。'
					},
					comparison: {
						p: 'Veyra は、既存の各方式が評価されている強みを取り入れつつ、繰り返し指摘される不満を避けています。',
						head: ['特徴', 'Flatpak', 'Snap', 'AppImage', 'Veyra'],
						rows: [
							['共有 Runtime', '○', '○', '△', '○'],
							['単一ファイル配布', '△', '×', '○', '○'],
							['サンドボックス', '○', '○', '×', '○'],
							['常駐デーモン不要', '○', '×', '○', '○'],
							['独自リポジトリ', '○', '△', '○', '○'],
							['自動更新', '○', '○', '△', '○'],
							['更新のユーザー制御', '○', '△', '△', '○'],
							['アトミック更新', '○', '○', '△', '○'],
							['依存関係の共有', '○', '○', '×', '○'],
							['オフライン実行', '○', '○', '○', '○'],
							['署名・信頼管理', '○', '○', '△', '○']
						],
						legend: '○＝標準機能または設計上の対応、△＝追加ツール・構成・条件付き、×＝基本的に非対応。実際の機能はバージョンや構成によって異なります。',
						takeTitle: '各方式から取り入れるもの',
						take: [
							['Flatpak', '共有 Runtime、サンドボックス、ポータルによるホスト連携、差分更新、複数リポジトリ。'],
							['Snap', 'トランザクション型更新、ロールバック、アプリケーションの独立性、任意設定の自動更新。'],
							['AppImage', '単一ファイル配布、インストール不要、リムーバブルメディアでの持ち運び、開発者による直接配布。']
						],
						avoidTitle: '意図的に避けるもの',
						avoid: [
							'必須の常駐デーモンと必須の中央集権ストア。',
							'強制的な自動更新。',
							'過剰な Runtime の同梱と依存関係の重複。',
							'分かりにくい権限設定。',
							'更新・管理機能の欠如。',
							'ホスト環境との不必要な分離。'
						]
					},
					install: {
						p: 'Veyra は Rust ワークスペースとして配布されます。CLI とツールをソースからビルドし、PATH にインストールします。',
						reqTitle: '必要なもの',
						req: [
							'Linux（x86_64 または aarch64）',
							'Rust ツールチェーン（stable、1.88 以上）',
							'Sandbox モードを使う場合: bubblewrap と非特権ユーザー名前空間',
							'任意: xdg-desktop-portal、cgroups v2、Landlock 対応カーネル'
						],
						buildTitle: 'ソースからビルド',
						distTitle: 'ディストリビューションごとの注意',
						distHead: ['ディストリビューション', '備考'],
						dist: [
							['Debian / Ubuntu', 'sudo apt install bubblewrap。最近のリリースでは非特権ユーザー名前空間が既定で有効です。'],
							['Fedora', 'sudo dnf install bubblewrap。既定のカーネルで動作します。'],
							['Arch Linux', 'sudo pacman -S bubblewrap。既定のカーネルで動作します。'],
							['openSUSE', 'sudo zypper install bubblewrap。'],
							['Gentoo', 'sudo emerge sys-apps/bubblewrap。'],
							['NixOS / Guix', 'Veyra は FHS のパスに依存しません。バイナリをインストールし、bwrap が PATH にあることを確認してください。']
						],
						verifyTitle: 'インストールの確認',
						sandboxTitle: 'サンドボックスの対応状況',
						sandbox: 'Veyra は実行時にホストを検査し、実際に適用されるセキュリティ状態（S0〜S4）を報告します。利用できない機構を黙って無視することはありません。Bubblewrap がないホストでは、veyr run は Sandbox モードが利用できないことを報告します。Portable モードは引き続き利用できます。'
					}
				}
			: {
					eyebrow: 'DOCUMENTATION',
					title: 'Veyra Documentation',
					lead: 'Overview, philosophy, comparison with existing formats, and installation on Linux distributions.',
					toc: 'On this page',
					sections: {
						overview: 'Overview',
						philosophy: 'Philosophy',
						comparison: 'Comparison',
						install: 'Installation'
					},
					overview: {
						p1: 'Veyra is a universal application distribution and runtime system for Linux. It standardizes how Linux applications are packaged, distributed, verified, installed, and executed, independent of the host distribution\u2019s package manager and library versions.',
						p2: 'Veyra addresses five recurring problems in Linux application distribution:',
						tableHead: ['Problem', 'Veyra response'],
						rows: [
							['Every distribution has its own package format', 'One package format (VAPP) and one manifest model'],
							['System library versions differ between hosts', 'A shared, versioned Runtime with its own ABI'],
							['Application dependencies depend on the host', 'Runtime-owned userland; host provides only kernel and device interfaces'],
							['Update and security models differ per format', 'Content-addressed storage, atomic deployment, TUF-backed repositories'],
							['Developers must ship for many formats', 'One build, one package, every supported distribution']
						],
						note: 'Universal is a design goal, not a guarantee: Veyra targets a broad set of Linux environments through a common specification and compatibility layers, and reports per-feature compatibility explicitly.',
						archTitle: 'Architecture at a glance',
						arch: [
							['Package & Manifest layer', 'VAPP container, JSON manifest, dependency resolution, signatures.'],
							['Runtime layer', 'Shared, versioned, modular Runtimes with their own ABI.'],
							['Execution layer', 'Sandbox (Bubblewrap, namespaces, Seccomp, Landlock, cgroups v2, portals) and Portable engines.'],
							['Host integration', 'Wayland, X11, PipeWire, D-Bus, GPU, filesystem, portals.'],
							['Storage', 'Content-addressed objects, immutable deployments, atomic switching, rollback, garbage collection.'],
							['Repository', 'OCI Image Layout, TUF metadata, Ed25519 signatures.']
						]
					},
					philosophy: {
						quote: 'Freedom without Friction.',
						quoteSub: 'Universal. Portable. Independent.',
						p1: 'Veyra is not a sum of Flatpak, AppImage, and Snap. It takes only the parts those systems are valued for and deliberately avoids the designs users and developers complain about. It is a new Linux application distribution platform that solves their problems.',
						principlesTitle: 'Design principles',
						principles: [
							['No Mandatory Daemon', 'Installing, running, and removing applications never requires a resident daemon.'],
							['No Centralized Store Dependency', 'No single company, store, or server is a condition of use.'],
							['User-Controlled Updates', 'Automation is available but never forced; the default is notification.'],
							['Shared Runtime First', 'Runtimes are shared across applications to reduce duplication.'],
							['Portable by Design', 'Single-file distribution and offline execution are first-class.'],
							['Sandbox by Default', 'Isolation is the default; other modes are explicit choices.'],
							['Transparent Permissions', 'Permissions are human-readable, inspectable, and user-managed.'],
							['Native Desktop Integration', 'Wayland, XDG, D-Bus, PipeWire, and other standards are preferred.'],
							['No Unnecessary Duplication', 'Content-addressed storage avoids storing the same bytes twice.'],
							['Open Distribution', 'Developers, organizations, and communities may operate their own repositories.']
						],
						tradeoffTitle: 'The central trade-off',
						tradeoff: 'Veyra does not trade security for convenience, nor convenience for security. Sandboxing is the default, while host features that applications legitimately need are reachable through explicit, inspectable permissions and standard desktop interfaces. Users control updates. Developers distribute freely. No single vendor or distribution is a dependency.'
					},
					comparison: {
						p: 'Veyra learns from the strengths of each existing format while avoiding their recurring complaints.',
						head: ['Feature', 'Flatpak', 'Snap', 'AppImage', 'Veyra'],
						rows: [
							['Shared Runtime', 'Yes', 'Yes', 'Partial', 'Yes'],
							['Single-file distribution', 'Partial', 'No', 'Yes', 'Yes'],
							['Sandbox', 'Yes', 'Yes', 'No', 'Yes'],
							['No resident daemon required', 'Yes', 'No', 'Yes', 'Yes'],
							['Independent repositories', 'Yes', 'Partial', 'Yes', 'Yes'],
							['Automatic updates', 'Yes', 'Yes', 'Partial', 'Yes'],
							['User-controlled updates', 'Yes', 'Partial', 'Partial', 'Yes'],
							['Atomic update', 'Yes', 'Yes', 'Partial', 'Yes'],
							['Dependency sharing', 'Yes', 'Yes', 'No', 'Yes'],
							['Offline execution', 'Yes', 'Yes', 'Yes', 'Yes'],
							['Signature and trust management', 'Yes', 'Yes', 'Partial', 'Yes']
						],
						legend: 'Yes = standard feature or supported by design; Partial = requires additional tools, configuration, or conditions; No = not supported. Actual capabilities vary by version and configuration.',
						takeTitle: 'What Veyra takes from each',
						take: [
							['Flatpak', 'Shared Runtime, sandboxing, portal-based host integration, differential updates, multiple repositories.'],
							['Snap', 'Transactional updates, rollback, application independence, optional automatic updates.'],
							['AppImage', 'Single-file distribution, no installation required, portability on removable media, direct distribution by developers.']
						],
						avoidTitle: 'What Veyra deliberately avoids',
						avoid: [
							'Mandatory resident daemons and mandatory central stores.',
							'Forced automatic updates.',
							'Oversized Runtimes and duplicated dependencies.',
							'Hard-to-understand permission settings.',
							'Missing update and management features.',
							'Unnecessary separation from the host environment.'
						]
					},
					install: {
						p: 'Veyra is distributed as a Rust workspace. Build the CLI and tools from source, then install them into your PATH.',
						reqTitle: 'Requirements',
						req: [
							'Linux (x86_64 or aarch64)',
							'Rust toolchain (stable, 1.88 or newer)',
							'For sandbox mode: bubblewrap and unprivileged user namespaces',
							'Optional: xdg-desktop-portal, cgroups v2, Landlock-capable kernel'
						],
						buildTitle: 'Build from source',
						distTitle: 'Distribution notes',
						distHead: ['Distribution', 'Notes'],
						dist: [
							['Debian / Ubuntu', 'sudo apt install bubblewrap. Unprivileged user namespaces are enabled by default on recent releases.'],
							['Fedora', 'sudo dnf install bubblewrap. Works with the default kernel.'],
							['Arch Linux', 'sudo pacman -S bubblewrap. Works with the default kernel.'],
							['openSUSE', 'sudo zypper install bubblewrap.'],
							['Gentoo', 'sudo emerge sys-apps/bubblewrap.'],
							['NixOS / Guix', 'Veyra does not depend on FHS paths; install the binaries and ensure bwrap is available in PATH.']
						],
						verifyTitle: 'Verify the installation',
						sandboxTitle: 'Sandbox support',
						sandbox: 'Veyra inspects the host at execution time and reports the effective security state (S0–S4). Unavailable mechanisms are never silently ignored. On hosts without Bubblewrap, veyr run reports that sandbox mode is unavailable; Portable mode remains available.'
					}
				}
	);

	const buildCode = `git clone https://github.com/Verya-linux/Veyra
cd Veyra
cargo build --release
sudo install -m 0755 target/release/veyr /usr/local/bin/veyr
sudo install -m 0755 target/release/veyra-build /usr/local/bin/veyra-build
sudo install -m 0755 target/release/veyra-runtime-build /usr/local/bin/veyra-runtime-build
sudo install -m 0755 target/release/veyra-repo-build /usr/local/bin/veyra-repo-build
sudo install -m 0755 target/release/veyra-inspect /usr/local/bin/veyra-inspect`;

	const verifyCode = `veyr --version
veyr runtime list
veyr repo add ${REPO_URL} --yes
veyr search hello`;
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
		<a href="#overview">{copy.sections.overview}</a>
		<a href="#philosophy">{copy.sections.philosophy}</a>
		<a href="#comparison">{copy.sections.comparison}</a>
		<a href="#install">{copy.sections.install}</a>
	</aside>

	<article class="docs-content">
		<!-- Overview -->
		<section id="overview" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.overview}</h2>
			<p>{copy.overview.p1}</p>
			<p>{copy.overview.p2}</p>
			<div class="table-wrap">
				<table class="table">
					<thead>
						<tr>
							{#each copy.overview.tableHead as h (h)}
								<th>{h}</th>
							{/each}
						</tr>
					</thead>
					<tbody>
						{#each copy.overview.rows as row (row[0])}
							<tr>
								<td>{row[0]}</td>
								<td>{row[1]}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
			<p class="note">{copy.overview.note}</p>

			<h3>{copy.overview.archTitle}</h3>
			<ul class="arch-list">
				{#each copy.overview.arch as item (item[0])}
					<li>
						<strong>{item[0]}</strong> — {item[1]}
					</li>
				{/each}
			</ul>
		</section>

		<!-- Philosophy -->
		<section id="philosophy" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.philosophy}</h2>
			<blockquote class="quote">
				<strong>{copy.philosophy.quote}</strong><br />
				<span>{copy.philosophy.quoteSub}</span>
			</blockquote>
			<p>{copy.philosophy.p1}</p>

			<h3>{copy.philosophy.principlesTitle}</h3>
			<ol class="principles">
				{#each copy.philosophy.principles as item (item[0])}
					<li>
						<strong>{item[0]}</strong> — {item[1]}
					</li>
				{/each}
			</ol>

			<h3>{copy.philosophy.tradeoffTitle}</h3>
			<p>{copy.philosophy.tradeoff}</p>
		</section>

		<!-- Comparison -->
		<section id="comparison" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.comparison}</h2>
			<p>{copy.comparison.p}</p>
			<div class="table-wrap">
				<table class="table compare-table">
					<thead>
						<tr>
							{#each copy.comparison.head as h (h)}
								<th>{h}</th>
							{/each}
						</tr>
					</thead>
					<tbody>
						{#each copy.comparison.rows as row (row[0])}
							<tr>
								<td>{row[0]}</td>
								<td>{row[1]}</td>
								<td>{row[2]}</td>
								<td>{row[3]}</td>
								<td class="veyra-cell">{row[4]}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
			<p class="note">{copy.comparison.legend}</p>

			<h3>{copy.comparison.takeTitle}</h3>
			<div class="take-grid">
				{#each copy.comparison.take as item (item[0])}
					<div class="take card">
						<h4>{item[0]}</h4>
						<p>{item[1]}</p>
					</div>
				{/each}
			</div>

			<h3>{copy.comparison.avoidTitle}</h3>
			<ul class="avoid-list">
				{#each copy.comparison.avoid as item (item)}
					<li>{item}</li>
				{/each}
			</ul>
		</section>

		<!-- Installation -->
		<section id="install" class="doc-section" {@attach reveal()}>
			<h2>{copy.sections.install}</h2>
			<p>{copy.install.p}</p>

			<h3>{copy.install.reqTitle}</h3>
			<ul>
				{#each copy.install.req as item (item)}
					<li>{item}</li>
				{/each}
			</ul>

			<h3>{copy.install.buildTitle}</h3>
			<CodeBlock code={buildCode} label="shell" />

			<h3>{copy.install.distTitle}</h3>
			<div class="table-wrap">
				<table class="table">
					<thead>
						<tr>
							{#each copy.install.distHead as h (h)}
								<th>{h}</th>
							{/each}
						</tr>
					</thead>
					<tbody>
						{#each copy.install.dist as row (row[0])}
							<tr>
								<td>{row[0]}</td>
								<td>{row[1]}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>

			<h3>{copy.install.verifyTitle}</h3>
			<CodeBlock code={verifyCode} label="shell" />

			<h3>{copy.install.sandboxTitle}</h3>
			<p>{copy.install.sandbox}</p>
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
		font-size: 17px;
		margin: 28px 0 10px;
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
	.doc-section ul,
	.doc-section ol {
		margin: 0 0 12px;
		padding-left: 22px;
	}
	.doc-section li {
		margin: 6px 0;
	}
	.note {
		color: var(--muted) !important;
		font-size: 13px !important;
	}

	.quote {
		margin: 0 0 18px;
		padding: 14px 18px;
		border-left: 3px solid var(--accent-2);
		border-radius: 0 12px 12px 0;
		background: color-mix(in srgb, var(--accent-2) 8%, transparent);
	}
	.quote strong {
		font-size: 16px;
		color: var(--text);
	}
	.quote span {
		color: var(--muted);
		font-size: 13px;
		letter-spacing: 0.04em;
	}

	.table-wrap {
		overflow-x: auto;
		margin: 14px 0;
		border: 1px solid var(--border);
		border-radius: 14px;
		background: var(--bg-elev);
	}
	.table {
		width: 100%;
		border-collapse: collapse;
		font-size: 13.5px;
	}
	.table th,
	.table td {
		padding: 11px 14px;
		text-align: left;
		border-bottom: 1px solid var(--border-soft);
		vertical-align: top;
	}
	.table th {
		color: var(--muted);
		font-size: 11.5px;
		font-weight: 750;
		letter-spacing: 0.06em;
		text-transform: uppercase;
		white-space: nowrap;
	}
	.table td {
		color: var(--text-soft);
	}
	.table tbody tr:last-child td {
		border-bottom: none;
	}
	.compare-table td:not(:first-child) {
		text-align: center;
		white-space: nowrap;
	}
	.veyra-cell {
		color: var(--accent-3) !important;
		font-weight: 700;
	}

	.arch-list {
		list-style: none;
		padding-left: 0 !important;
	}
	.arch-list li {
		padding: 10px 14px;
		margin: 8px 0 !important;
		border: 1px solid var(--border);
		border-radius: 12px;
		background: var(--bg-elev);
	}
	.arch-list strong {
		color: var(--text);
	}

	.principles li {
		margin: 9px 0 !important;
	}
	.principles strong {
		color: var(--text);
	}

	.take-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 12px;
		margin: 12px 0 18px;
	}
	.take {
		padding: 18px;
	}
	.take h4 {
		font-size: 14px;
		margin-bottom: 6px;
		color: var(--accent-3);
	}
	.take p {
		font-size: 13px !important;
		margin: 0;
		color: var(--muted) !important;
	}

	.avoid-list li {
		color: var(--muted) !important;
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
		.take-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
