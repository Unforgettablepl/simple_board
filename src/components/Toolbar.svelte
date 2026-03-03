<script module lang="ts">
  export interface Button {
    id: string;
    icon: string;
    active: boolean;
    clickHandler: (this: Button) => void;
  }
</script>

<script lang="ts">
  let { buttons } : { buttons: Button[] } = $props();
</script>

<nav class="toolbar bg-purple-200 rounded-full inline-flex content-center gap-0">
  {#each buttons as button (button.id)}
    <button
      class="toolbar-btn inline-flex m-3 aspect-square hover:cursor-pointer
      rounded-full overflow-hidden transition-transform active:scale-90
      {button.active ? 'bg-purple-900 text-purple-200' : 'text-purple-900'}"
      onclick={() => button.clickHandler()}
    >
      <span class="material-symbols-outlined text-5xl! hover:bg-black/10 p-2">
        {button.icon}
      </span>
    </button>
  {/each}
</nav>

<style>
  .material-symbols-outlined {
    font-variation-settings:
      'FILL' 0,
      'wght' 400,
      'GRAD' 0,
      'opsz' 40;
  }
</style>