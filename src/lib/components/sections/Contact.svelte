<script lang="ts">
  import { emailLink, linkedInLink, whatsappLink } from '$lib/api/socials';

  import bg from '$lib/components/graphics/hero-bg.svg';
  import Wrappper from '$lib/components/widgets/Wrappper.svelte';

  import Email from '$lib/components/graphics/social/Email.svelte';
  import LinkedIn from '$lib/components/graphics/social/Linkedin.svelte';
  import Whatsapp from '$lib/components/graphics/social/Whatsapp.svelte';

  import { faArrowRight } from '@fortawesome/free-solid-svg-icons';
  import Saos from 'saos';
  import Fa from 'svelte-fa';

  const contacts = [
    {
      label: 'Email me',
      href: emailLink,
      icon: Email,
      back: 'dark:bg-red-400',
      front: 'bg-red-400 dark:border-red-400 dark:text-red-400'
    },
    {
      label: 'LinkedIn',
      href: linkedInLink,
      icon: LinkedIn,
      back: 'dark:bg-blue-400',
      front: 'bg-blue-400 dark:border-blue-400 dark:text-blue-400'
    },
    {
      label: 'WhatsApp me',
      href: whatsappLink,
      icon: Whatsapp,
      back: 'dark:bg-primary',
      front: 'bg-custom-1 dark:border-primary dark:text-primary'
    }
  ];
</script>

<section
  id="contact"
  class="bg-cover bg-no-repeat bg-center duration-500"
  style="background-image: url({bg});"
>
  <Wrappper>
    <div
      class="w-full py-20 md:py-28 grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center"
    >
      <!-- Headline -->
      <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
        <div>
          <h4 class="dark:text-white duration-500">Got something in mind?</h4>
          <h1 class="mt-2 mb-8 dark:text-white duration-500">
            Let's build
            <span class="block text-primary">something</span>
          </h1>

          <!-- Sticker -->
          <div
            class="inline-block -rotate-3 bg-primary border-2 border-slate-900 px-5 py-2 shadow-[4px_4px_0_0_#0f172a]"
          >
            <h4>Open to work</h4>
          </div>
        </div>
      </Saos>

      <!-- Contact buttons -->
      <div class="flex flex-col gap-6 md:gap-8">
        {#each contacts as contact}
          <Saos animation={'scale-up-center 1s cubic-bezier(0.4, 0, 0.2, 1) both'} once>
            <!-- Shadow -->
            <a
              href={contact.href}
              target="_blank"
              rel="noreferrer"
              class="block bg-slate-900 {contact.back} duration-200"
            >
              <!-- Button -->
              <div
                class="{contact.front} -translate-x-1 -translate-y-1 hover:-translate-x-1.5 hover:-translate-y-1.5 active:translate-x-0 active:translate-y-0 flex items-center gap-5 border-2 border-slate-900 text-text dark:bg-slate-900 px-6 py-5 duration-200"
              >
                <div class="w-8 h-8 flex-shrink-0">
                  <svelte:component this={contact.icon} />
                </div>
                <span class="flex-1 text-lg md:text-xl font-semibold">{contact.label}</span>
                <Fa icon={faArrowRight} />
              </div>
            </a>
          </Saos>
        {/each}
      </div>
    </div>
  </Wrappper>
</section>
