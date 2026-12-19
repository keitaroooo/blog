<script>
  import { page } from '$app/stores';

  function getSegment(pathname) {
    const parts = pathname.split('/').filter(Boolean);
    return parts[0] || '';
  }
</script>

<style>
  nav {
    align-items: center;
    display: flex;
    flex: 1;
    font-family: var(--font-family-sans);
    font-weight: 700;
    font-size: 16px;
    justify-content: flex-end;
  }

  a {
    color: var(--color-neutral-solid-gray-900);
    text-decoration: none;
    padding: 8px;
    display: block;
    position: relative;
    margin-left: 8px;
  }

  a:visited {
    color: var(--color-neutral-solid-gray-900);
    text-decoration: none;
  }

  a:hover {
    color: var(--color-key-900);
    text-decoration: none;
  }

  a::before {
    content: '';
    position: absolute;
    left: 8px;
    right: 8px;
    bottom: 2px;
    height: 3px;
    background: transparent;
  }

  .selected,
  .selected:visited {
    color: var(--color-key-900);
  }

  .selected::before {
    background: var(--color-key-900);
  }
</style>

<nav>
  <a class={getSegment($page.url.pathname) === '' ? 'selected' : ''} href="/">home</a>
  <a class={getSegment($page.url.pathname) === 'about' ? 'selected' : ''} href="/about">about</a>
  <a class={getSegment($page.url.pathname) === 'blog' ? 'selected' : ''} href="/blog">blog</a>
</nav>
