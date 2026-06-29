<script lang="ts">
    import Image from "../Image/heroimg1.png"
</script>

<section class="pt-36 pb-20">
	<div class="mx-auto max-w-7xl px-6">
		<div class="grid items-center gap-12 lg:grid-cols-2">
			
			<!-- LEFT SIDE -->
			<div>
				<div class="badge">
					<div class="badge-dot"></div>
					<span>Tech Company</span>
				</div>

				<h2 class="mt-8 text-5xl font-medium leading-[1.1]  lg:text-7xl" style="font-family: var(--font-brand);">
					Future-Ready
					<br />
					<span class="text-[#5E9DF0]">Web Servies</span>
					<br />
					Today
				</h2>

				<p class="mt-8 max-w-xl text-lg text-gray-500">
					We deliver cutting-edge Web services that empower your
					business to stay ahead in a rapidly evolving digital world.
				</p>

				<div class="mt-10 flex gap-4">
					<a href="/contact" class="btn-primary">
						Get Started
					</a>

					<a href="/contact" class="btn-secondary">
						Contact Us
					</a>
				</div>
			</div>

			<!-- RIGHT SIDE -->
			<div class="relative">
				<!-- Social Card -->
				<div class="absolute left-8 top-0 z-10 flex gap-4 rounded-b-3xl rounded-t-xl bg-white px-6 py-4 shadow-lg">
					<div class="h-7 w-7 bg-[#232323]"></div>
					<div class="h-7 w-7 bg-[#5E9DF0]"></div>
					<div class="h-7 w-7 bg-[#232323]"></div>
				</div>

				<!-- Main Image -->
				<img src={Image} alt="Team working" class="h-[650px] w-full rounded-[32px] object-cover"/>
			</div>
		</div>
	</div>
</section>