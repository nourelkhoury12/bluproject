<script lang="ts">
	type Service = {
		title: string;
		description: string;
	
	};

	const services: Service[] = [
		{
			title: 'QR Menu Solutions',
			description:
				'Modern digital QR menus for restaurants, cafes, and food businesses. Customers can scan a QR code and browse your menu instantly on their phones.'
		},
		{
			title: 'CRM Systems',
			description:
				'Custom Customer Relationship Management (CRM) solutions to help businesses manage customers, sales, leads, appointments, and business operations efficiently.'
		},
		{
			title: 'E-Commerce Websites',
			description:
				'Complete online stores with secure payment integration, product management, inventory tracking, and order processing to help you sell online.'

		},
		{
			title: 'Custom Websites',
			description:
				'Tailor-made web solutions built according to your unique business requirements, including custom features, integrations, and workflows.'
		}
	];
</script>

<section class="py-24">
	<div class="mx-auto max-w-7xl px-6">

		<!-- Header -->
		<div class="mb-16 grid gap-8 lg:grid-cols-2">
			<div>
				<div class="badge">
					<div class="badge-dot"></div>
					<span>Our services</span>
				</div>
			</div>
		</div>

		<!-- Cards -->
		<div class="grid gap-8 md:grid-cols-2">
			{#each services as service}
				<div class="flex gap-6 rounded-[32px] border border-gray-200 p-8 transition hover:shadow-lg">
					<div>
						<h3 class="mb-4 text-3xl font-medium">
							{service.title}
						</h3>

						<p class="leading-8 text-gray-500">
							{service.description}
						</p>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>