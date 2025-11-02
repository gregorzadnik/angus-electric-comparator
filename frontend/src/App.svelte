<script>
  export let name = 'World';
</script>

<main>
  <h1>Hello {name}!</h1>
  <p>Welcome to your Svelte app.</p>
</main>

<style>
  main {
    text-align: center;
    padding: 1em;
    max-width: 240px;
    margin: 0 auto;
  }

  h1 {
    color: #ff3e00;
    font-size: 2em;
  }

  p {
    font-size: 1.2em;
  }
</style>