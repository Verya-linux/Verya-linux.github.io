<script lang="ts">
	let { size = 36, class: className = '' }: { size?: number; class?: string } = $props();
</script>

<svg
	width={size}
	height={size}
	viewBox="0 0 48 48"
	fill="none"
	class="veyra-logo {className}"
	aria-hidden="true"
>
	<defs>
		<linearGradient id="veyra-logo-grad" x1="0" y1="0" x2="1" y2="1">
			<stop offset="0%" stop-color="#8b6cff" />
			<stop offset="55%" stop-color="#4f8cff" />
			<stop offset="100%" stop-color="#35c7ff" />
		</linearGradient>
	</defs>
	<rect x="2" y="2" width="44" height="44" rx="12" fill="url(#veyra-logo-grad)" />
	<path
		d="M14 14h6.2l3.8 12.2L27.8 14H34l-7.2 20h-5.6L14 14z"
		fill="#ffffff"
	/>
</svg>

<style>
	.veyra-logo {
		display: block;
		flex-shrink: 0;
		filter: drop-shadow(0 0 14px rgba(79, 140, 255, 0.32));
	}
</style>
