<script module lang="ts">
  export interface FABlistItem {
    id: string;
    icon: string;
    name: string;
    clickHandler: () => void;
  }
</script>

<script lang="ts">
    let {itemlist}: {
        itemlist: FABlistItem[]
    } = $props();
</script>

<div class="absolute bottom-full mb-2 flex flex-col gap-1 right-0 items-end">
  {#each itemlist as item (item.id)}
    <button class="fab-item p-0.5 hover:brightness-90 rounded-full inline-flex
    hover:cursor-pointer overflow-hidden justify-center content-center
    bg-purple-200 text-purple-900" onclick={() => item.clickHandler()} >
      <span class="material-symbols-outlined text-4xl! pl-3 pb-2 pt-2">
        {item.icon}
      </span>
      <span class="content-center mr-3 text-xl">
        {item.name}
      </span>
    </button>
  {/each}
</div>