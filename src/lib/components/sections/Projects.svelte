<script lang="ts">
  import Wrappper from '$lib/components/widgets/Wrappper.svelte';

  import { faPlay } from '@fortawesome/free-solid-svg-icons';
  import Saos from 'saos';
  import Fa from 'svelte-fa';

  // TODO: replace placeholders with real projects.
  // Set `video` to a clip URL (e.g. /videos/project.mp4 in static/) to show it in the card.
  const projects: { name: string; description: string; tags: string[]; video?: string }[] = [
    {
      name: 'AmLife Retail',
      description:
        'Powers financial and operational insights across 200+ outlets, tracking customer referrals, staff performance, team sales, and commission analytics in one centralized platform.',
      tags: ['Svelte5', 'postgresql', 'Bun', 'ElysiaJS'],
      video: '/videos/project-1.mp4'
    },
    {
      name: 'UES',
      description:
        'Same look as AmLife Retail, but an entirely separate system with its own deployment. This standalone platform runs 25+ wellness centres, handling everything from check-in to checkout, plus stock movements and customer management.',
      tags: ['Svelte5', 'TypeScript', 'Prisma', 'Bun', 'PostgreSQL', 'ElysiaJS'],
      video: '/videos/project-2.mp4'
    },
    {
      name: 'AmLife Retail Experience',
      description:
        'Try before you buy, by ear. A standalone tablet experience that lets retail customers explore our sound therapy right on the shop floor.',
      tags: ['Svelte5', 'TypeScript', 'TailwindCSS'],
      video: '/videos/project-3.mp4'
    }
  ];
</script>

<section class="w-full relative pt-10">
  <Wrappper>
    <div class="w-full pb-20">
      <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
        <h1 class="my-4 md:my-6 lg:my-8 dark:text-white duration-500" id="projects">Projects</h1>
        <p class="mb-8 dark:text-slate-300">
          A few things I have shipped. Short demo clips are on the way.
        </p>
      </Saos>

      <div class="flex flex-col gap-8 md:gap-10">
        {#each projects as project}
          <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
            <!-- Shadow -->
            <div class="bg-slate-900 dark:bg-primary duration-200">
              <!-- Card -->
              <div
                class="-translate-x-1 -translate-y-1 hover:-translate-x-1.5 hover:-translate-y-1.5 border-4 border-slate-900 dark:border-primary bg-white dark:bg-slate-800 flex flex-col md:flex-row duration-200"
              >
                <!-- Media -->
                <div
                  class="md:w-[60%] border-b-4 md:border-b-0 md:border-r-4 border-slate-900 dark:border-primary"
                >
                  <div
                    class="aspect-video bg-custom-1 dark:bg-slate-700 flex items-center justify-center overflow-hidden"
                  >
                    {#if project.video}
                      <video
                        src={project.video}
                        class="w-full h-full object-cover"
                        autoplay
                        muted
                        loop
                        playsinline
                      >
                        <track kind="captions" />
                      </video>
                    {:else}
                      <div class="flex items-center gap-3 text-text dark:text-slate-300">
                        <Fa icon={faPlay} />
                        <h4 class="dark:text-slate-300">Demo coming soon</h4>
                      </div>
                    {/if}
                  </div>
                </div>

                <!-- Text -->
                <div class="md:w-[40%] p-6 lg:p-8 flex flex-col justify-center">
                  <h3 class="mb-3 lg:text-3xl dark:text-white">{project.name}</h3>
                  <p class="mb-5 dark:text-slate-300">{project.description}</p>
                  <div class="flex flex-wrap gap-2">
                    {#each project.tags as tag}
                      <p
                        class="text-sm px-3 py-1 border-2 border-slate-900 dark:border-slate-400 bg-custom-1 dark:bg-slate-700 dark:text-slate-300"
                      >
                        #{tag}
                      </p>
                    {/each}
                  </div>
                </div>
              </div>
            </div>
          </Saos>
        {/each}
      </div>
    </div>
  </Wrappper>
</section>
