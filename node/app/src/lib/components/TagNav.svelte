<script>
  export let tags = [];
  export let current = '';
</script>

<nav class="tag-nav">
  <a href="/blog" class:selected={!current}>すべて</a>
  {#each tags as item}
    <a
      href="/blog/tag/{encodeURIComponent(item.tag)}"
      class:selected={item.tag === current}
    ><span class="name">{item.tag}</span><span class="count">{item.count}</span></a>
  {/each}
</nav>

<style>
  nav {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4em 0.8em;
    margin: 0 0 2em;
    font-family: var(--font-family-sans);
    font-weight: 700;
    font-size: 16px;
  }

  .count {
    margin-left: 0.35em;
    color: var(--color-neutral-solid-gray-700);
    font-weight: 400;
    font-size: 16px;
  }

  a.selected,
  a.selected:visited {
    color: var(--color-key-900);
  }

  a.selected .name {
    text-decoration: underline;
    text-decoration-thickness: 2px;
  }
</style>
