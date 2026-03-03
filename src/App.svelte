<script lang="ts">
  import "./app.css";
  import Toolbar, {type Button} from './components/Toolbar.svelte';
  import FAB from './components/FAB.svelte';
  let pageChangeToolbar: Button[] = $state([
    { id: 'prevPage', icon: 'arrow_upward', active: false, clickHandler: function() { this.active = !this.active } },
    { id: 'nextPage', icon: 'arrow_downward', active: false, clickHandler: function() { this.active = !this.active } },
  ]);
  let writingToolsToolbar: Button[] = $state([
    { id: 'pen', icon: 'edit', active: false, clickHandler: function() { this.active = !this.active } },
    { id: 'eraser', icon: 'ink_eraser', active: false, clickHandler: function() { this.active = !this.active } },
    { id: 'select', icon: 'select', active: false, clickHandler: function() { this.active = !this.active } },
  ]);
</script>

<svelte:head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />
</svelte:head>

<div class="fixed bottom-5 right-5 flex gap-3 items-center">
  <Toolbar buttons={pageChangeToolbar}/>
  <Toolbar buttons={writingToolsToolbar}/>
  <FAB icon="more_vert" clickHandler={() => console.log('FAB clicked!')}/>
</div>

<main>

</main>
