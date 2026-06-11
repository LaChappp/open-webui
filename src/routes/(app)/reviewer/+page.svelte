<script lang="ts">
	import { getContext } from 'svelte';

	const i18n = getContext('i18n');
</script>

<div class="flex flex-col h-full w-full">
	<div class="px-5 py-4 border-b border-gray-50 dark:border-gray-850">
		<div class="flex items-center gap-2 text-gray-900 dark:text-gray-100">
			<svg
				xmlns="http://www.w3.org/2000/svg"
				fill="none"
				viewBox="0 0 24 24"
				stroke-width="1.5"
				stroke="currentColor"
				class="size-5"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					d="m15.75 10.5 4.72-4.72a.75.75 0 0 1 1.28.53v11.38a.75.75 0 0 1-1.28.53l-4.72-4.72M4.5 18.75h9a2.25 2.25 0 0 0 2.25-2.25v-9a2.25 2.25 0 0 0-2.25-2.25h-9A2.25 2.25 0 0 0 2.25 7.5v9a2.25 2.25 0 0 0 2.25 2.25Z"
				/>
			</svg>
			<span class="text-lg font-medium">{$i18n.t('Reviewer')}</span>
		</div>
	</div>

	<div class="flex flex-1 items-center justify-center text-gray-500 dark:text-gray-400">
		<div class="text-center">
			<div class="text-sm">Reviewer — POC</div>
			<div class="text-xs mt-1">Replayer + notes à venir.</div>
		</div>
	</div>
</div>
