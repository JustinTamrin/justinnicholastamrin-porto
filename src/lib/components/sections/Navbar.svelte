<script lang="ts">
  import { onMount } from 'svelte';
  import { hamburgerMenuExpanded } from '$lib/config';
  import { navLinks } from '$lib/components/navigation';

  import ThemeButton from '$lib/components/widgets/ThemeButton.svelte';
  import Hamburger from '$lib/components/buttons/Hamburger.svelte';

  let scrollY = 0;
  let prevScrollpos = 0;
  let active = navLinks[0].link;

  onMount(() => updateActive());

  function onScroll() {
    autoHideMenu();
    updateActive();
  }

  // Highlight the link whose section is currently in view
  function updateActive() {
    let current = navLinks[0].link;
    for (const link of navLinks) {
      const el = document.getElementById(link.link);
      if (el && el.getBoundingClientRect().top <= 160) current = link.link;
    }
    // Last section is too short to pass the threshold, so mark it when scrolled to the bottom
    const atBottom =
      window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 2;
    if (atBottom) current = navLinks[navLinks.length - 1].link;
    active = current;
  }

  function autoHideMenu() {
    if (scrollY > prevScrollpos + 250 || scrollY < prevScrollpos - 250) {
      hamburgerMenuExpanded.set(false);
      prevScrollpos = scrollY;
    }
  }
</script>

<svelte:window bind:scrollY on:scroll={onScroll} />

<nav class="fixed top-4 left-1/2 -translate-x-1/2 z-40 w-max max-w-[calc(100%-1rem)]">
  <div
    class="flex items-center gap-1 sm:gap-2 px-3 sm:px-5 py-2 rounded-full border-[3px] border-slate-900 dark:border-primary bg-white dark:bg-slate-800 shadow-[4px_4px_0_0_#0f172a] dark:shadow-[4px_4px_0_0_#22ddcd] duration-300"
  >
    <!-- Monogram -->
    <a
      href="/"
      class="relative font-jetbrains font-bold text-xl text-text dark:text-white mr-2 sm:mr-4"
      aria-label="Home"
    >
      <span class="absolute left-0.5 top-0.5 text-primary select-none" aria-hidden="true">JNT</span>
      <span class="relative">JNT</span>
    </a>

    <!-- Links (desktop) -->
    <div class="hidden lg:flex items-center gap-1">
      {#each navLinks as link}
        <a
          href="#{link.link}"
          class="px-5 py-1.5 rounded-full border-2 font-semibold text-text dark:text-white duration-200 {active ===
          link.link
            ? 'bg-primary/70 dark:bg-primary dark:text-text border-slate-900'
            : 'border-transparent hover:bg-primary/20'}"
        >
          {link.text}
        </a>
      {/each}
    </div>

    <!-- Divider -->
    <span class="hidden lg:block w-0.5 h-6 mx-2 bg-slate-900 dark:bg-white" />

    <!-- Availability -->
    <span class="flex items-center gap-2 px-2 text-text dark:text-white font-medium">
      <span class="w-2.5 h-2.5 rounded-full bg-green-500" />
      <span class="hidden sm:inline">Available</span>
    </span>

    <!-- Dark mode toggle -->
    <div class="px-2 flex items-center">
      <ThemeButton iconOnly />
    </div>

    <!-- Hamburger menu (mobile) -->
    <Hamburger />
  </div>
</nav>
