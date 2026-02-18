<script>
  import { onMount } from 'svelte';
  import Loading from './lib/Loading.svelte';
  import CoverPage from './lib/CoverPage.svelte';
  import Page from './lib/Page.svelte';
  import { fade } from 'svelte/transition';


  let currentPage = 'loading';

  onMount(() => {
    setTimeout(() => {
      currentPage = 'cover';
    }, 3000); // 3 seconds
  });

  function goToPage() {
    currentPage = 'form';
  }
</script>

<main>
  {#if currentPage === 'loading'}
    <Loading/>
  {:else if currentPage === 'cover'}
    <CoverPage on:proceed={goToPage} />
  {:else if currentPage === 'form'}
    <Page />
  {/if}
</main>