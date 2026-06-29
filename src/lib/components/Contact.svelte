<script lang="ts">
	type Feature = {
		title: string;
		description: string;
	};



	let firstName = $state('');
	let lastName = $state('');
	let email = $state('');
	let phone = $state('');
</script>

<section class="py-24">
	<div class="mx-auto max-w-7xl px-6">
		<div class="grid gap-16 lg:grid-cols-2">

			<!-- FORM -->
			<div class="rounded-[32px] border border-gray-200 p-12">
				<h2 class="mb-10 text-4xl font-medium">
					Send us Message
				</h2>

				<form class="space-y-6">

					<div class="grid gap-6 md:grid-cols-2">

						<div>
							<label for="f_name" class="mb-2 block font-medium">
								First Name
								<span class="text-red-500">*</span>
							</label>

							<input
								bind:value={firstName}
								type="text"
								placeholder="First Name"
								class="w-full rounded-xl border border-gray-200 bg-gray-50 px-5 py-4 outline-none"
							/>
						</div>

						<div>
							<label for="l_name" class="mb-2 block font-medium">
								Last Name
								<span class="text-red-500">*</span>
							</label>

							<input
								bind:value={lastName}
								type="text"
								placeholder="Last Name"
								class="w-full rounded-xl border border-gray-200 bg-gray-50 px-5 py-4 outline-none"
							/>
						</div>

					</div>

					<div>
						<label for="email" class="mb-2 block font-medium">
							Email Address
							<span class="text-red-500">*</span>
						</label>

						<input
							bind:value={email}
							type="email"
							placeholder="Email Address"
							class="w-full rounded-xl border border-gray-200 bg-gray-50 px-5 py-4 outline-none"
						/>
					</div>

					<div>
						
						<label for="ph_number" class="mb-2 block font-medium">
							Phone Number
							<span class="text-red-500">*</span>
						</label>

						<input
							bind:value={phone}
							type="tel"
							placeholder="Phone Number"
							class="w-full rounded-xl border border-gray-200 bg-gray-50 px-5 py-4 outline-none"
						/>
					</div>

					<button type="submit" class="btn-primary">
						Send Message
					</button>
				</form>
			</div>

			<!-- CONTENT -->
			<div>
				<div class="badge">
					<div class="badge-dot"></div>
					<span>Contact Us</span>
				</div>

				
				<h2 class="mt-8 text-5xl font-medium leading-[1.1]  lg:text-7xl" style="font-family: var(--font-brand);">
					Let's Build 
					<br />
					<span class="text-[#5E9DF0]">Something</span>
					<br />
					Great Together
				</h2>

				<p class="mt-8 max-w-2xl text-lg leading-8 text-gray-500">
					We're here to answer your questions, discuss your ideas,
					and help you find the right IT solutions for your business.
					Reach out to our team today and let's start building
					innovative strategies that drive real results.
				</p>

	
			</div>

		</div>
	</div>
</section>