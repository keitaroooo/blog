<script>
  import { page } from '$app/stores';
</script>

<style>
  h1, p {
    margin: 0 auto;
  }

  h1 {
    font-size: 32px;
    font-weight: 700;
    margin: 0 0 0.5em 0;
  }

  p {
    margin: 1em auto;
  }
</style>

<svelte:head>
  <title>{$page.status}</title>
</svelte:head>

<h1>{$page.status}</h1>

<p>{$page.error?.message}</p>
