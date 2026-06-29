<script lang="ts">
	import Image from '$lib/Image/chooseusimg1.png';

	import {
		CogOutline,
		PaletteOutline,
		RocketOutline,
		ChartPieOutline
	} from 'flowbite-svelte-icons';

	type Service = {
		title: string;
		description: string;
		icon: any;
	};

	const leftServices: Service[] = [
		{
			title: 'Custom Solutions',
			description:
				'Every business is unique. We build tailored digital solutions that match your goals and requirements.',
			icon: CogOutline
		},
		{
			title: 'Modern Design',
			description:
				'Clean, responsive, and user-friendly designs that deliver a great experience on all devices.',
			icon: PaletteOutline
		}
	];

	const rightServices: Service[] = [
		{
			title: 'Fast & Reliable',
			description:
				'We develop high-performance websites and systems that are secure, scalable, and dependable.',
			icon: RocketOutline
		},
		{
			title: 'Business Growth',
			description:
				'From QR menus to e-commerce platforms and CRM systems, our solutions help businesses grow and succeed online.',
			icon: ChartPieOutline
		}
	];
</script>

<section class="py-24">
	<div class="mx-auto max-w-7xl px-6">
		<!-- Badge -->
		<div class="mb-8 flex justify-center">
			<div class="badge">
				<div class="badge-dot"></div>
				<span>Why Choose Us</span>
			</div>
		</div>

		<!-- Heading -->
		<h2
			class="mx-auto mb-20 max-w-4xl text-center text-5xl font-medium leading-tight lg:text-7xl"
			style="font-family: var(--font-brand);"
		>
			Building Smarter
			<br />
			<span class="text-[#5E9DF0]">Businesses Together</span>
		</h2>

		<div class="grid items-center gap-10 lg:grid-cols-[1fr_420px_1fr]">
			<!-- Left -->
			<div class="space-y-8">
				{#each leftServices as service}
					<div class="rounded-[32px] border border-gray-200 bg-white p-10 text-center">
						<div class="mb-8 flex justify-center text-[#5E9DF0]">
							<service.icon class="h-12 w-12" />
						</div>

						<h3 class="mb-4 text-2xl font-semibold">
							{service.title}
						</h3>

						<p class="leading-8 text-gray-500">
							{service.description}
						</p>
					</div>
				{/each}
			</div>

			<!-- Center Image -->
			<div>
				<img
					src={Image}
					alt="Business Support"
					class="h-full w-full rounded-[32px] object-cover"
				/>
			</div>

			<!-- Right -->
			<div class="space-y-8">
				{#each rightServices as service}
					<div class="rounded-[32px] border border-gray-200 bg-white p-10 text-center">
						<div class="mb-8 flex justify-center text-[#5E9DF0]">
							<service.icon class="h-12 w-12" />
						</div>

						<h3 class="mb-4 text-2xl font-semibold">
							{service.title}
						</h3>

						<p class="leading-8 text-gray-500">
							{service.description}
						</p>
					</div>
				{/each}
			</div>
		</div>
	</div>
</section>