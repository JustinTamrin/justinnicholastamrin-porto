<script lang="ts">
  import type { ButtonColorVariant } from '$lib/components/colors';

  import bg from '$lib/components/graphics/hero-bg.svg';
  import photo from '$lib/img/justin-hero.jpg';

  import Button from '$lib/components/buttons/Button.svelte';
  import Wrappper from '$lib/components/widgets/Wrappper.svelte';

  import { faArrowRight } from '@fortawesome/free-solid-svg-icons';
  import Fa from 'svelte-fa';

  const secondaryButton: ButtonColorVariant = { key: 'secondary' };
</script>

<section>
  <!-- Background image -->
  <div
    class="bg-cover bg-no-repeat bg-center flex relative duration-500"
    style="background-image: url({bg});"
  >
    <div class="w-full flex pt-28 pb-16 md:pt-32 md:pb-20">
      <Wrappper>
        <div
          class="w-full grid grid-cols-1 gap-y-10 lg:gap-y-0 lg:grid-cols-[5fr_3fr] lg:gap-x-8 my-auto"
        >
          <!-- Intro (col 1, row 1) -->
          <div class="w-full lg:col-start-1 lg:row-start-1 duration-500">
            <h4 id="home" class="dark:text-white duration-500">Hello, my name is</h4>
            <h1 class="lg:mb-8 lg:text-5xl xl:text-6xl dark:text-white duration-500">
              Justin Nicholas
              <span class="block text-primary">Tamrin</span>
            </h1>
          </div>

          <!-- Photo card (mobile: after intro; desktop: col 2 spanning both rows) -->
          <div
            class="w-full max-w-xs sm:max-w-sm lg:max-w-md mx-auto lg:col-start-2 lg:row-start-1 lg:row-span-2 lg:self-center relative px-4 pt-6"
          >
            <div class="rotate-3 bg-slate-900 dark:bg-custom-4 duration-200">
              <div
                class="aspect-square -translate-x-3 -translate-y-3 border-4 border-slate-900 dark:border-custom-4 bg-custom-4 dark:bg-slate-800 overflow-hidden duration-200"
              >
                <img src={photo} alt="Justin Nicholas Tamrin" class="w-full h-full object-cover" />
              </div>
            </div>

            <!-- Sticker -->
            <div
              class="absolute top-0 left-0 -rotate-6 bg-primary border-2 border-slate-900 px-5 py-2 shadow-[3px_3px_0_0_#0f172a]"
            >
              <h4>Open to work</h4>
            </div>
          </div>

          <!-- Terminal + CTA (col 1, row 2) -->
          <div class="w-full lg:col-start-1 lg:row-start-2 duration-500">
            <!-- Terminal -->
            <div class="mb-10 ml-2 sm:ml-0 bg-slate-900 dark:bg-primary duration-200">
              <div
                class="-translate-x-2 -translate-y-2 border-2 border-slate-900 dark:border-primary bg-slate-800 dark:bg-slate-900 font-jetbrains text-xs sm:text-sm lg:text-base xl:text-lg duration-200"
              >
                <!-- Title bar -->
                <div class="flex items-center gap-2 px-5 py-3 bg-slate-700 dark:bg-slate-800">
                  <span class="w-3 h-3 rounded-full bg-red-400" />
                  <span class="w-3 h-3 rounded-full bg-yellow-400" />
                  <span class="w-3 h-3 rounded-full bg-primary" />
                  <span class="ml-4 text-slate-400">justin@portfolio: ~</span>
                </div>

                <!-- Body -->
                <div class="px-4 sm:px-6 py-5 leading-loose text-slate-300">
                  <div>
                    <span class="text-primary">~$</span>
                    <span class="text-white font-semibold">whoami</span>
                  </div>
                  <div>full-stack dev · backend-minded</div>
                  <div>
                    <span class="text-primary">~$</span>
                    <span class="text-white font-semibold">cat about.txt</span>
                  </div>
                  <div>3 yrs building APIs, web apps &amp; scalable system architectures.</div>
                  <div>Off the clock: crossFit, books and chess</div>
                  <div>
                    <span class="text-primary">~$</span>
                    <span class="cursor inline-block w-2.5 h-5 align-middle bg-primary" />
                  </div>
                </div>
              </div>
            </div>

            <!-- CTA -->
            <div class="flex flex-wrap gap-4 sm:gap-6">
              <a href="#projects">
                <Button noDarkVariant={false}>
                  <span class="flex items-center gap-3">
                    See my projects <Fa icon={faArrowRight} />
                  </span>
                </Button>
              </a>
              <a href="#contact">
                <Button variant={secondaryButton} noDarkVariant={false}>Contact me</Button>
              </a>
            </div>
          </div>
        </div>
      </Wrappper>
    </div>
  </div>
</section>

<style>
  .cursor {
    animation: blink 1s step-end infinite;
  }

  @keyframes blink {
    50% {
      opacity: 0;
    }
  }
</style>
