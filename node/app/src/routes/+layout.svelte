<script>
  import Header from '$lib/components/Header.svelte';
</script>

<style>
  .layout {
    display: flex;
    flex-direction: column;
    min-height: 100%;
    min-height: 100vh;
  }

  main {
    flex: 1;
    position: relative;
    margin: 0 auto;
    max-width: 1400px;
    background-color: var(--color-neutral-white);
    padding: 2em 1.5em;
    box-sizing: border-box;
    width: 100%;
    display: flex;
    flex-direction: column;
  }

  footer {
    color: var(--color-neutral-solid-gray-700);
    font-size: 14px;
    line-height: 1.7;
    font-family: var(--font-family-sans);
    margin: 0 auto;
    max-width: 1400px;
    padding: 1.5em 2em;
    text-align: center;
    width: 100%;
  }
</style>

<div class="layout">
  <Header />

  <main>
    <slot />
  </main>

  <footer>
    <span>
      <a href="/terms">Terms</a>
      |
      <a href="/privacy">Privacy</a>
      |
      <a href="/contact">Contact</a>
    </span>
    <br/>
    <span>
      &copy; {new Date().getFullYear()} KeitarooOO Blog.
      Powered by <a href="https://kit.svelte.dev" target="_blank">SvelteKit</a>.
      Template by <a href="https://www.twitter.com/Charca" target="_blank">Maxi Ferreira</a>.
    </span>
  </footer>
</div>
