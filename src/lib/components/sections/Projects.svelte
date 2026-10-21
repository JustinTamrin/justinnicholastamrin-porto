<script lang="ts">
  import Wrappper from '$lib/components/widgets/Wrappper.svelte';

  import { faPlay } from '@fortawesome/free-solid-svg-icons';
  import Saos from 'saos';
  import Fa from 'svelte-fa';

  // TODO: replace placeholders with real projects.
  // Set `video` to a clip URL (e.g. /videos/project.mp4 in static/) to show it in the card.
  const projects: { name: string; description: string; tags: string[]; video?: string }[] = [
    {
      name: 'Project One',
      description: 'Short description of what this project does and who it is for.',
      tags: ['nestjs', 'postgresql']
    },
    {
      name: 'Project Two',
      description: 'Short description of what this project does and who it is for.',
      tags: ['flutter', 'dart']
    },
    {
      name: 'Project Three',
      description: 'Short description of what this project does and who it is for.',
      tags: ['svelte', 'typescript']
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

      <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
        <div class="grid gap-6 md:gap-8 sm:grid-cols-2 lg:grid-cols-3">
          {#each projects as project}
            <!-- Shadow -->
            <div class="bg-slate-900 dark:bg-primary duration-200">
              <!-- Card -->
              <div
                class="h-full -translate-x-1 -translate-y-1 hover:-translate-x-1.5 hover:-translate-y-1.5 border-4 border-slate-900 dark:border-primary bg-white dark:bg-slate-800 duration-200"
              >
                <!-- Media -->
                <div
                  class="aspect-video border-b-4 border-slate-900 dark:border-primary bg-custom-1 dark:bg-slate-700 flex items-center justify-center"
                >
                  {#if project.video}
                    <video
                      src={project.video}
                      class="w-full h-full object-cover"
                      controls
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

                <!-- Text -->
                <div class="p-4">
                  <h3 class="mb-2 dark:text-white">{project.name}</h3>
                  <p class="mb-4 dark:text-slate-300">{project.description}</p>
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
          {/each}
        </div>
      </Saos>
    </div>
  </Wrappper>
</section>
