<style>
  .home-container {
    align-items: center;
    display: flex;
    flex: 1;
    justify-content: center;
    margin: 2em 0;
    min-height: 400px;
  }

  .home-copy {
    flex: 1;
  }

  h1 {
    display: inline;
    font-weight: 700;
    font-size: 32px;
    line-height: 1.5;
    margin-bottom: 0.5em;
    padding: 0 0.1em;
    color: var(--color-neutral-solid-gray-900);
    background: linear-gradient(transparent 62%, var(--color-primitive-yellow-300) 62%);
  }

  p {
    font-size: 1.4em;
    line-height: 1.5;
  }

  figure {
    margin: 0 1em;
    text-align: center;
  }

  figcaption {
    font-size: .8em;
    font-style: italic;
  }

  img {
    width: 100%;
    max-width: 400px;
  }

  @media (max-width: 1020px) {
    p {
      font-size: 1.2em;
    }

    img {
      max-width: 300px;
    }
  }

  @media (max-width: 800px) {
    .home-container {
      flex-direction: column;
    }

    .home-copy {
      flex: 0;
      padding-bottom: 2em;
      text-align: center;
    }
  }
</style>

<svelte:head>
  <title>KeitarooOO Blog</title>
</svelte:head>

<div class="home-container">
  <div class="home-copy">
    <h1>Welcome to KeitarooOO Blog</h1>
  </div>
</div>
