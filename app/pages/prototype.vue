<script setup lang="ts">
import { experiences } from "@/data/experience";
import { profile } from "@/data/profile";
import { projects } from "@/data/projects";
import type { Experience, Project } from "@/types";

/**
 * Prototype of a carved-form design: one continuous surface, with cards cut
 * into it. The page reads the same data as the home page. It is not linked
 * from the site and search engines must skip it.
 */
definePageMeta({ layout: false });

const { t } = useI18n();

useHead({
	title: computed((): string => `Prototype | ${profile.name}`),
});

useSeoMeta({
	robots: "noindex, nofollow",
});

/** The projects in the default order. Returns a new list. */
const orderedProjects: Project[] = [...projects].sort(
	(first: Project, second: Project): number => first.order - second.order,
);

/** The experiences, as listed in the data. */
const listedExperiences: Experience[] = experiences;
</script>

<template>
	<div class="carved-surface min-h-svh px-6 py-16 md:px-12 lg:px-24">
		<div class="mx-auto max-w-4xl">
			<header class="carved-hero">
				<p class="font-mono text-xs uppercase tracking-widest text-neutral-500 dark:text-neutral-400">
					Prototype · carved form
				</p>
				<h1 class="mt-4 py-0 text-5xl font-bold tracking-tight md:text-7xl">
					{{ profile.name }}
				</h1>
				<p class="mt-4 font-mono text-lg uppercase tracking-widest text-neutral-700 dark:text-neutral-300">
					{{ t("job_title") }}
				</p>
				<NuxtLink
					to="/"
					class="mt-8 inline-block font-mono text-sm text-neutral-600 hover:text-neutral-950 dark:text-neutral-400 dark:hover:text-white"
				>
					← Back to the portfolio
				</NuxtLink>
			</header>

			<section class="mt-20" aria-labelledby="prototype-projects">
				<h2 id="prototype-projects" class="mb-8">Projects</h2>
				<ul class="space-y-8">
					<li
						v-for="project in orderedProjects"
						:key="project.slug"
						class="carved-card"
					>
						<h3 class="py-0 text-2xl font-semibold tracking-tight">
							{{ project.name }}
						</h3>
						<p class="mt-1 font-mono text-xs uppercase tracking-wider text-neutral-500 dark:text-neutral-400">
							{{ project.domain.join(" • ") }}
						</p>
						<p class="mt-4 max-w-prose leading-relaxed text-neutral-800 dark:text-neutral-200">
							{{ project.description }}
						</p>
						<ul class="mt-4 flex flex-wrap gap-2">
							<li
								v-for="tool in project.tools"
								:key="tool"
								class="carved-chip"
							>
								{{ tool }}
							</li>
						</ul>
						<p class="mt-6 flex flex-wrap gap-4 font-mono text-sm">
							<a v-if="project.link" :href="project.link" target="_blank" rel="noopener noreferrer">
								{{ t(project.linkLabelKey ?? "live_demo") }}
							</a>
							<a v-if="project.github" :href="project.github" target="_blank" rel="noopener noreferrer">
								GitHub
							</a>
						</p>
					</li>
				</ul>
			</section>

			<section class="mt-20" aria-labelledby="prototype-experience">
				<h2 id="prototype-experience" class="mb-8">Experience</h2>
				<ul class="space-y-8">
					<li
						v-for="experience in listedExperiences"
						:key="experience.company + experience.role + experience.start"
						class="carved-card"
					>
						<p class="font-mono text-xs text-neutral-500 dark:text-neutral-400">
							{{ experience.start }} – {{ experience.end ?? t("present") }}
						</p>
						<h3 class="py-0 text-xl font-semibold tracking-tight">
							{{ experience.role }}
						</h3>
						<p class="mt-1 text-sm font-medium text-neutral-700 dark:text-neutral-300">
							{{ experience.company }} · {{ experience.employmentType }}
						</p>
						<ul class="mt-4 max-w-prose list-outside list-disc space-y-1.5 pl-4 text-sm leading-relaxed text-neutral-700 marker:text-neutral-400 dark:text-neutral-300">
							<li v-for="point in experience.achievements" :key="point">
								{{ point }}
							</li>
						</ul>
					</li>
				</ul>
			</section>
		</div>
	</div>
</template>

<style scoped>
@reference "assets/css/main.css";

/* One continuous surface. Cards are cut into it with inset shadows, as a
   form carved out of one block. Only the neutral scale is used. */
.carved-surface {
	@apply bg-neutral-100 dark:bg-neutral-900;
}

.carved-hero {
	@apply rounded-[3rem] bg-neutral-100 p-10 md:p-16 dark:bg-neutral-900;
	box-shadow:
		inset 0 3px 10px rgb(28 25 23 / 0.16),
		inset 0 -2px 0 rgb(255 255 255 / 0.5);
}

.carved-card {
	@apply rounded-[2rem] bg-neutral-100 p-8 md:p-10 dark:bg-neutral-900;
	box-shadow:
		inset 0 3px 10px rgb(28 25 23 / 0.16),
		inset 0 -2px 0 rgb(255 255 255 / 0.5);
}

.carved-chip {
	@apply rounded-full bg-neutral-200 px-3 py-1 font-mono text-xs text-neutral-800 dark:bg-neutral-800 dark:text-neutral-200;
	box-shadow: inset 0 1px 3px rgb(28 25 23 / 0.2);
}

:global(.dark) .carved-hero,
:global(.dark) .carved-card {
	box-shadow:
		inset 0 3px 10px rgb(0 0 0 / 0.6),
		inset 0 -2px 0 rgb(255 255 255 / 0.06);
}

:global(.dark) .carved-chip {
	box-shadow: inset 0 1px 3px rgb(0 0 0 / 0.6);
}
</style>
