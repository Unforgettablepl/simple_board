<script lang="ts">
    import "./FABmenu.svelte"
    import FABmenu, {type FABlistItem} from "./FABmenu.svelte";
    let {
        icon,
        clickHandler,
    } : {
        icon: string;
        clickHandler: () => void;
    } = $props();
    function onclick() {
        clickHandler();
        isOpen = !isOpen;
    }
    let isOpen: boolean = $state(false);
    let test: FABlistItem[] = $state([
        { id: 'edit', icon: 'edit', name: 'Edit', clickHandler: function() { console.log('Edit clicked!') } },
        { id: 'delete', icon: 'delete', name: 'Delete', clickHandler: function() { console.log('Delete clicked!') } },
        { id: 'share', icon: 'share', name: 'Share', clickHandler: function() { console.log('Share clicked!') } },
    ]);
</script>

<div class="relative">
  {#if isOpen}
    <FABmenu itemlist={test}/>
  {/if}
  <button class="fab-btn hover:brightness-90 rounded-3xl inline-flex
  p-3 aspect-square hover:cursor-pointer overflow-hidden transition-transform
  active:scale-90 {isOpen ? 'bg-purple-900 text-purple-200' : 'bg-purple-200 text-purple-900'}"
  {onclick} >
    <span class="material-symbols-outlined text-5xl! p-2 transition-transform {isOpen ? 'rotate-90' : ''}">
      {isOpen ? "close" : icon}
    </span>
  </button>
</div>