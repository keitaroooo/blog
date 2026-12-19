<script>
  import Logo from './Logo.svelte';
  import Nav from './Nav.svelte';
</script>

<style>
  header {
    position: sticky;
    top: 0;
    z-index: 40;
    width: 100%;
    background: var(--color-neutral-white);
    border-bottom: 1px solid var(--color-neutral-solid-gray-420);
  }

  /* K-mark rainbow stays on this 3px bar and the logo itself. */
  header::after {
    content: '';
    display: block;
    height: 3px;
    background: linear-gradient(90deg, #0000ff, #00ffff, #00ff00, #ffff00, #ff0000, #ff00ff);
  }

  .inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    margin: 0 auto;
    max-width: 1400px;
    padding: 12px 16px;
    width: 100%;
  }
</style>

<header>
  <div class="inner">
    <Logo />
    <Nav />
  </div>
</header>
