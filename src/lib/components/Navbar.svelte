<script lang="ts">
	
	import Logo from '$lib/Image/logo b.png';
	import { slide } from 'svelte/transition';

	let mobileMenuOpen = $state(false);
	type NavItem = {
		label: string;
		href: string;
		dropdown?: boolean;
	};

	const navItems: NavItem[] = [
		{ label: 'Home', href: '#home' },
		{ label: 'About', href: '#about' },
		{ label: 'Services', href: '#services' },
		{ label: 'Choose Us', href: '#us' },
		{ label: 'Contact Us', href: '#contact' }
	];
</script>

<nav class="fixed top-0 left-0 z-50 w-full bg-[#232323]">
	<div class="mx-auto max-w-7xl px-6">
		<div class="grid h-24 grid-cols-[auto_1fr_auto] items-center">
			
			<!-- Logo -->
			<a href="/" class="flex items-center gap-3">
				<img src={Logo} alt="bluProject Logo" class="h-12 w-auto"/>

				<span class="text-2xl font-semibold text-white" style="font-family: 'Paytone One', sans-serif;">
					bluProject
				</span>
			</a>

			<!-- Desktop Nav -->
			<div class="hidden lg:flex items-center justify-center gap-12">
				{#each navItems as item}
					<a
						href={item.href}
						class="flex items-center gap-1 text-white transition hover:text-[#5E9DF0]"
					>
						{item.label}

						{#if item.dropdown}
							<svg
								class="h-4 w-4"
								fill="none"
								stroke="currentColor"
								viewBox="0 0 24 24"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M19 9l-7 7-7-7"
								/>
							</svg>
						{/if}
					</a>
				{/each}
			</div>

			<!-- Mobile Toggle -->
			<!-- svelte-ignore a11y_consider_explicit_label -->
			<button
				class="justify-self-end text-white lg:hidden"
				onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
			>
				<svg
					class="h-7 w-7"
					fill="none"
					stroke="currentColor"
					viewBox="0 0 24 24"
				>
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M4 6h16M4 12h16M4 18h16"
					/>
				</svg>
			</button>
		</div>

		<!-- Mobile Menu -->
		{#if mobileMenuOpen}
			<div transition:slide={{duration: 250}} 
			class="border-t border-gray-700 py-6 lg:hidden">
				<div class="flex flex-col gap-5">
					{#each navItems as item}
						<a
							href={item.href}
							class="text-white hover:text-[#5E9DF0]"
							onclick={() => (mobileMenuOpen = false)}
						>
							{item.label}
						</a>
					{/each}
				</div>
			</div>
		{/if}
	</div>
</nav>