<script lang="ts">
import Image from "$lib/Image/aboutusImg.png"
	type Stat = {
		label: string;
		value: string;
	};

</script>

<section class="py-24">
	<div class="mx-auto max-w-7xl px-6">
		<div class="grid items-center gap-16 lg:grid-cols-2">
			<!-- LEFT -->
			<div>
				<div class="badge">
					<div class="badge-dot"></div>
					<span>About us</span>
				</div>

				<h2 class="mt-8 text-5xl font-medium leading-[1.1]  lg:text-7xl" style="font-family: var(--font-brand);">
					Custom Solutions
					<br />
					<span class="text-[#5E9DF0]">Built Around</span>
					<br />
					Your Business
				</h2>

				<p class="mt-8 max-w-xl text-lg leading-8 text-gray-500">
					bluProject is a web development studio helping
					businesses build their digital presence from the ground up.
					From custom websites and management software to QR menu
					systems and CRM tools, we design solutions that fit your
					workflow — not the other way around.
				</p>

				<div class="mt-10 flex gap-4">
					<a href="/contact" class="btn-primary">learn more</a>
					<a href="/contact" class="btn-secondary">Contact Us</a>
				</div>
			</div>

			<!-- RIGHT -->
			<div class="relative">
				<img src={Image} alt="IT Support Team" class="w-full rounded-[32px] object-cover"/>

				<!-- Floating Card -->
				<div class="absolute bottom-10 left-10 right-10 rounded-[32px] bg-white p-6 shadow-xl">
					<div class="flex items-center gap-6">
						<div>
							<h5 class="text-2xl font-semibold">
								$ Flexible Pricing
							</h5>

							<p class="mt-2 text-gray-500">
								Every project gets a custom quote tailored to your needs
								and budget — long-term support plans available too.
							</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>