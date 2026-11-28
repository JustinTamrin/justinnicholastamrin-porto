<script lang="ts">
  import bg from '$lib/components/graphics/hero-bg.svg';

  import Button from '$lib/components/buttons/Button.svelte';
  import Wrappper from '$lib/components/widgets/Wrappper.svelte';

  import { faCaretRight, faDownload } from '@fortawesome/free-solid-svg-icons';
  import Saos from 'saos';
  import Fa from 'svelte-fa';

  const cvLink = '/Justin-Nicholas-Tamrin-CV.pdf';

  const experiences = [
    {
      role: 'Full-Stack Developer',
      company: 'AmLife International',
      period: 'Nov 2024 – now',
      current: true,
      tagline: 'The tech behind a wellness and retail business in 5 countries.',
      points: [
        'Built a multi-country platform from scratch across MY, TW, SG, ID and HK',
        'Shipped a retail ops platform used daily by every store staff member',
        'Moved 80% of legacy workflows onto a modern system',
        'Bringing IoT and AI into our products with the PM team'
      ],
      tags: ['TypeScript', 'Svelte5', 'ElysiaJs', 'Bun', 'PostgreSQL', 'Prisma'],
      marker: 'bg-primary'
    },
    {
      role: 'Front-End Dev & UI/UX Designer',
      company: 'Digitalfren',
      period: 'Apr – Aug 2024',
      current: false,
      tagline: 'Where design met code, from wireframe to working UI.',
      points: [
        'Designed UI/UX, wireframes and flowcharts that guided the build',
        'Built responsive pages and reusable components',
        'Ran QA across front end and back end'
      ],
      tags: ['UI/UX', 'Wireframing', 'Frontend', 'QA'],
      marker: 'bg-red-400'
    }
  ];

  const education = {
    degree: "B.IT, Taylor's × UWE",
    detail: 'Business Intelligence · CGPA 3.78',
    period: '2021 – 2024'
  };
</script>

<section
  class="w-full relative pt-10 bg-cover bg-no-repeat bg-center duration-500"
  style="background-image: url({bg});"
>
  <Wrappper>
    <div class="w-full pb-20">
      <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
        <h1 class="my-4 md:my-6 lg:my-8 dark:text-white duration-500" id="experience">
          Experience
        </h1>
        <p class="mb-8 dark:text-slate-300">Where I've been shipping things.</p>
      </Saos>

      <!-- Timeline -->
      <div class="relative pl-8 sm:pl-12">
        <!-- Line -->
        <div
          class="absolute left-[7px] top-8 bottom-6 w-1 bg-slate-900 dark:bg-white duration-200"
        />

        <div class="flex flex-col gap-8 md:gap-10">
          {#each experiences as exp}
            <div class="relative">
              <!-- Marker -->
              <div
                class="absolute -left-8 sm:-left-12 top-6 w-5 h-5 border-2 border-slate-900 dark:border-white {exp.marker} duration-200"
              />

              <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
                <!-- Shadow -->
                <div class="bg-slate-900 dark:bg-primary duration-200">
                  <!-- Card -->
                  <div
                    class="-translate-x-1 -translate-y-1 hover:-translate-x-1.5 hover:-translate-y-1.5 border-4 border-slate-900 dark:border-primary bg-white dark:bg-slate-800 p-6 lg:p-8 duration-200"
                  >
                    <!-- Header -->
                    <div class="flex flex-wrap items-start justify-between gap-4 mb-5">
                      <div>
                        <h2 class="lg:text-3xl dark:text-white">{exp.role}</h2>
                        <p class="dark:text-slate-300">{exp.company}</p>
                      </div>
                      <span
                        class="font-jetbrains font-semibold text-sm px-4 py-1.5 border-2 border-slate-900 shadow-[3px_3px_0_0_#0f172a] text-text {exp.current
                          ? 'bg-primary'
                          : 'bg-white dark:bg-slate-700 dark:border-white dark:text-white dark:shadow-[3px_3px_0_0_#ffffff]'}"
                      >
                        {exp.period}
                      </span>
                    </div>

                    <p class="italic mb-5 dark:text-slate-300">{exp.tagline}</p>

                    <ul class="flex flex-col gap-2 mb-6">
                      {#each exp.points as point}
                        <li class="flex items-start gap-3">
                          <span class="text-primary text-sm mt-1"><Fa icon={faCaretRight} /></span>
                          <p class="dark:text-slate-300">{point}</p>
                        </li>
                      {/each}
                    </ul>

                    <div class="flex flex-wrap gap-2">
                      {#each exp.tags as tag}
                        <p
                          class="text-sm px-3 py-1 border-2 border-slate-900 dark:border-slate-400 bg-custom-1 dark:bg-slate-700 dark:text-slate-300"
                        >
                          #{tag}
                        </p>
                      {/each}
                    </div>
                  </div>
                </div>
              </Saos>
            </div>
          {/each}

          <!-- Education -->
          <div class="relative">
            <!-- Marker -->
            <div
              class="absolute -left-8 sm:-left-12 top-1/2 -translate-y-1/2 w-5 h-5 border-2 border-slate-900 dark:border-white bg-custom-4 duration-200"
            />

            <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
              <!-- Shadow -->
              <div class="bg-slate-900 dark:bg-custom-4 duration-200">
                <!-- Card -->
                <div
                  class="-translate-x-1 -translate-y-1 border-4 border-slate-900 dark:border-custom-4 bg-custom-4 dark:bg-slate-800 px-6 py-4 flex flex-wrap items-center justify-between gap-x-6 gap-y-2 duration-200"
                >
                  <p class="dark:text-white">
                    <span class="font-bold">{education.degree}</span> · {education.detail}
                  </p>
                  <span class="font-jetbrains font-bold text-text dark:text-white">
                    {education.period}
                  </span>
                </div>
              </div>
            </Saos>
          </div>
        </div>
      </div>

      <!-- Download CV -->
      <div class="mt-10">
        <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
          <a href={cvLink} download>
            <Button noDarkVariant={false}>
              <span class="flex items-center gap-3">
                Download CV <Fa icon={faDownload} />
              </span>
            </Button>
          </a>
        </Saos>
      </div>
    </div>
  </Wrappper>
</section>
