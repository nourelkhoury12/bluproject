<script lang="ts">
	import Logo from '$lib/Image/logo b.png';

	import {
		InstagramSolid,
		FacebookSolid,
		LinkedinSolid,
		WhatsappSolid,
		MapPinOutline,
		EnvelopeSolid,
		PhoneOutline
	} from 'flowbite-svelte-icons';

	const companyLinks = [
		'About Us',
		'Portfolio',
		'Our Process',
		'Contact Us'
	];

	const services = [
		'QR Menu Solutions',
		'CRM Systems',
		'Informative Websites',
		'E-Commerce Websites',
		'Custom Websites'
	];

	const socialLinks = [
		{
			name: 'Instagram',
			icon: InstagramSolid,
			url: 'https://instagram.com/yourpage'
		},
		{
			name: 'Facebook',
			icon: FacebookSolid,
			url: 'https://facebook.com/yourpage'
		},
		{
			name: 'LinkedIn',
			icon: LinkedinSolid,
			url: 'https://linkedin.com/company/yourpage'
		},
		{
			name: 'WhatsApp',
			icon: WhatsappSolid,
			url: 'https://wa.me/your-number'
		}
	];
</script>

<footer class="w-full border-t border-gray-200 bg-white">
	<div class="mx-auto max-w-7xl px-6 py-16">

		<!-- Top Section -->
		<div class="grid gap-12 lg:grid-cols-[2fr_1fr_1fr_1fr]">

			<!-- Brand -->
			<div>
				<a href="/" class="mb-6 flex items-center gap-3">
					<img
						src={Logo}
						alt="bluProject Logo"
						class="h-12 w-auto"
					/>

					<span
						class="text-2xl font-semibold text-[#232323]"
						style="font-family: 'Paytone One', sans-serif;"
					>
						bluProject
					</span>
				</a>

				<p class="max-w-md leading-8 text-gray-500">
					We create modern digital solutions that help businesses grow.
					From QR menus and CRM systems to e-commerce stores and custom
					web applications, we deliver professional, scalable, and
					user-friendly solutions.
				</p>

				<p class="mt-8 font-medium text-gray-700">
					bluProject — Web Development & Digital Solutions
				</p>
			</div>

			<!-- Company -->
			<div>
				<h3 class="mb-6 text-lg font-semibold text-gray-900">
					Company
				</h3>

				<ul class="space-y-4">
					{#each companyLinks as link}
						<li>
							<a
								href="/"
								class="text-gray-500 transition-colors hover:text-[#5E9DF0]"
							>
								{link}
							</a>
						</li>
					{/each}
				</ul>
			</div>

			<!-- Services -->
			<div>
				<h3 class="mb-6 text-lg font-semibold text-gray-900">
					Services
				</h3>

				<ul class="space-y-4">
					{#each services as service}
						<li>
							<a
								href="/"
								class="text-gray-500 transition-colors hover:text-[#5E9DF0]"
							>
								{service}
							</a>
						</li>
					{/each}
				</ul>
			</div>

			<!-- Social -->
			<div>
				<h3 class="mb-6 text-lg font-semibold text-gray-900">
					Follow Us
				</h3>

				<ul class="space-y-4">
					{#each socialLinks as social}
						<li>
							<a
								href={social.url}
								target="_blank"
								rel="noopener noreferrer"
								class="flex items-center gap-3 text-gray-500 transition-colors hover:text-[#5E9DF0]"
							>
								<social.icon class="h-5 w-5" />
								<span>{social.name}</span>
							</a>
						</li>
					{/each}
				</ul>
			</div>

		</div>

		<!-- Divider -->
		<div class="my-12 h-px bg-gray-200"></div>

		<!-- Bottom Section -->
		<div class="flex flex-col gap-12 lg:flex-row lg:items-start lg:justify-between">

			<!-- Subscribe -->
			<div>
				<h3 class="mb-5 text-lg font-semibold text-gray-900">
					Subscribe Now
				</h3>

				<div class="flex flex-col gap-4 sm:flex-row">
					<input
						type="email"
						placeholder="Your email"
						class="h-12 w-full rounded-lg border border-gray-300 px-4 outline-none transition focus:border-[#5E9DF0] sm:w-72"
					/>

					<button class="btn-primary h-12 px-6">
						Subscribe
					</button>
				</div>
			</div>

			<!-- Contact -->
			<div>
				<h3 class="mb-5 text-lg font-semibold text-gray-900">
					Get in Touch
				</h3>

				<div class="flex flex-col gap-6 lg:flex-row lg:items-center">

					<div class="flex items-center gap-3">
						<MapPinOutline class="h-6 w-6 text-[#5E9DF0]" />
						<span class="text-gray-500">
							Jounieh Lebanon, Phoenecia Street
						</span>
					</div>

					<div class="hidden h-10 w-px bg-gray-300 lg:block"></div>

					<!-- <div class="flex items-center gap-3">
						<EnvelopeSolid class="h-6 w-6 text-[#5E9DF0]" />
						<span class="text-gray-500">
							hello@bluproject.com
						</span>
					</div> -->

					<div class="hidden h-10 w-px bg-gray-300 lg:block"></div>

					<div class="flex items-center gap-3">
						<PhoneOutline class="h-6 w-6 text-[#5E9DF0]" />
						<span class="text-gray-500">
							++961 76 316 290
						</span>
					</div>

				</div>
			</div>

		</div>

		<!-- Copyright -->
		<div class="mt-12 border-t border-gray-200 pt-6 text-center text-sm text-gray-500">
			© {new Date().getFullYear()} bluProject. All rights reserved.
		</div>

	</div>
</footer>