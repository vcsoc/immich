<script lang="ts">
  import ControlAppBar from '#lib/components/shared-components/ControlAppBar.svelte';
  import { assetMultiSelectManager } from '#lib/managers/asset-multi-select-manager.svelte.ts';
  import { IconButton } from '@immich/ui';
  import { mdiClose, mdiTagOutline } from '@mdi/js';
  import type { Snippet } from 'svelte';
  import { t } from 'svelte-i18n';
  import SelectionTags from './SelectionTags.svelte';

  let showTags = $state(false);
  const canTag = $derived(assetMultiSelectManager.isAllUserOwned && !assetMultiSelectManager.isAllTrashed);

  type Props = {
    children?: Snippet;
  };

  let { children }: Props = $props();

  const onClose = () => assetMultiSelectManager.clear();

  const assets = $derived(assetMultiSelectManager.assets);
</script>

<ControlAppBar {onClose} backIcon={mdiClose}>
  {#snippet leading()}
    <div class="font-medium text-primary">
      <p class="block sm:hidden">{assets.length}</p>
      <p class="hidden sm:block">{$t('selected_count', { values: { count: assets.length } })}</p>
    </div>
  {/snippet}
  {#snippet trailing()}
    {#if canTag}
      <IconButton
        icon={mdiTagOutline}
        aria-label={$t('tags')}
        aria-expanded={showTags}
        title={$t('tags')}
        shape="round"
        variant="ghost"
        onclick={() => (showTags = !showTags)}
      />
    {/if}
    {@render children?.()}
  {/snippet}
</ControlAppBar>

{#if canTag && showTags}
  <SelectionTags assetIds={assets.map(({ id }) => id)} onCollapse={() => (showTags = false)} />
{/if}
