<script lang="ts">
    import Navbar from '$lib/components/Navbar.svelte';
    import Hero from '$lib/components/Hero.svelte';
    import About from '$lib/components/About.svelte'
    import Contact from '$lib/components/Contact.svelte'
    import Footer from '$lib/components/Footer.svelte'
	import Services from '$lib/components/Services.svelte';
    import ChooseUs from '$lib/components/ChooseUs.svelte';
</script>


<Navbar/>
<section id="home" class="scroll-mt-24">
    <Hero />
</section>
<section id="about" class="scroll-mt-24">
    <About/>
</section>
<section id="services" class="scroll-mt-24">
    <Services />
</section>
<section id="us" class="scroll-mt-24">
    <ChooseUs />
</section>
<section id="contact" class="scroll-mt-24">
    <Contact />
</section>
<Footer />