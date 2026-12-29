<script lang="ts">
  import Combobox, { type ComboBoxOption } from '#lib/components/shared-components/Combobox.svelte';
  import { tagChangeConfirmationThreshold } from '#lib/constants.ts';
  import { authManager } from '#lib/managers/auth-manager.svelte.ts';
  import { createMutation, createQuery, executeMutation } from '#lib/queries/client.ts';
  import {
    getAllTagsQuery,
    getTagsForAssetsQuery,
    updateAssetTagsMutation,
    upsertTagsMutation,
  } from '#lib/queries/tag.query.ts';
  import { updateMyPreferencesMutation } from '#lib/queries/user.query.ts';
  import { Route } from '#lib/route.ts';
  import { Button, IconButton, modalManager } from '@immich/ui';
  import { mdiChevronRight, mdiTrashCanOutline } from '@mdi/js';
  import { t } from 'svelte-i18n';

  let { assetIds, onCollapse }: { assetIds: string[]; onCollapse: () => void } = $props();
  const enabled = $derived(authManager.preferences.tags.enabled);
  const preferences = createMutation(() => updateMyPreferencesMutation());
  const tags = createQuery(() => ({ ...getAllTagsQuery(), enabled }));
  const assignments = createQuery(() => ({ ...getTagsForAssetsQuery(assetIds), enabled }));
  const counts = $derived(new Map(assignments.data?.map((row) => [row.tagId, row.assetIds?.length ?? 0])));
  const assigned = $derived(tags.data?.filter((tag) => counts.has(tag.id)) ?? []);
  let busy = $state(false);
  let selectedOption = $state<ComboBoxOption>();
  const disabled = $derived(busy || !tags.isSuccess || !assignments.isSuccess || assignments.isFetching);

  const change = async (option: ComboBoxOption, remove = false) => {
    if (disabled || !option.label.trim()) {
      return;
    }
    const ids = assetIds;
    busy = true;
    try {
      if (
        ids.length > tagChangeConfirmationThreshold &&
        !(await modalManager.showDialog({
          prompt: $t('modify_tags_confirmation', { values: { count: ids.length } }),
        }))
      ) {
        return;
      }
      let id = option.id;
      if (!id) {
        const created = await executeMutation(upsertTagsMutation, [{ tagUpsertDto: { tags: [option.label.trim()] } }]);
        id = created?.[0]?.id;
      }
      if (id) {
        await executeMutation(updateAssetTagsMutation, [
          { assetIds: ids, tagIds: remove ? [] : [id], untagIds: remove ? [id] : [] },
        ]);
      }
    } finally {
      busy = false;
      selectedOption = undefined;
    }
  };
</script>

<aside
  aria-label={$t('tags')}
  class="fixed top-20 right-2 bottom-2 z-10 w-80 max-w-[calc(100vw-1rem)] overflow-y-auto rounded-2xl bg-white p-4 text-immich-fg shadow-xl dark:bg-immich-dark-gray dark:text-immich-dark-fg"
>
  <div class="mb-4 flex items-center justify-between">
    <h2 class="text-lg font-medium">{$t('tags')}</h2>
    <IconButton icon={mdiChevronRight} aria-label={$t('collapse')} variant="ghost" shape="round" onclick={onCollapse} />
  </div>
  {#if enabled}
    <Combobox
      label={$t('tag')}
      hideLabel
      placeholder={$t('search_tags')}
      allowCreate
      defaultFirstOption
      {disabled}
      bind:selectedOption
      options={(tags.data ?? [])
        .filter((tag) => counts.get(tag.id) !== assetIds.length)
        .map((tag) => ({ id: tag.id, label: tag.value, value: tag.id }))}
      onSelect={(option) => option && change(option)}
    />
    {#if tags.isError || assignments.isError}
      <p role="alert">{$t('errors.failed_to_tag_assets')}</p>
    {/if}
    <div class="my-4 flex flex-wrap gap-2" aria-live="polite">
      {#each assigned as tag (tag.id)}
        {const count = counts.get(tag.id)}
        <span class="inline-flex max-w-full items-center gap-1 rounded-full bg-primary/10 ps-3 text-sm text-primary">
          <span class="truncate" title={tag.value}>{tag.value}</span>
          {#if count !== assetIds.length}
            <span title={$t('tag_on_some_selected_assets', { values: { count, total: assetIds.length } })}>
              {count}/{assetIds.length}
            </span>
          {/if}
          <IconButton
            icon={mdiTrashCanOutline}
            aria-label={`${$t('remove_tag')}: ${tag.value}`}
            size="small"
            shape="round"
            variant="ghost"
            {disabled}
            onclick={() => change({ id: tag.id, label: tag.value, value: tag.id }, true)}
          />
        </span>
      {/each}
    </div>
    <a class="text-sm font-medium text-primary hover:underline" href={Route.tags()}>
      {$t('explorer')} &rsaquo; {$t('tags')}
    </a>
  {:else}
    <p class="mb-4 text-sm">{$t('tag_feature_description')}</p>
    <Button
      disabled={preferences.isPending}
      onclick={() => preferences.mutate([{ userPreferencesUpdateDto: { tags: { enabled: true, sidebarWeb: true } } }])}
    >
      {$t('enable')}
    </Button>
  {/if}
</aside>
