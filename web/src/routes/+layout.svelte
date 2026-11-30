<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/favicon.png';
	import { circuitFooter } from '#lib/circuit-footer';

	let { children } = $props();

	const phoneDisplay = '(260) 248-1269';
	const phoneHref = '+12602481269';
	const emailAddress = 'support@bbsystems.us';
	let navOpen = $state(false);

	// Sticky-header polish: a shadow once the page has scrolled, plus a thin
	// reading-progress bar along the header's bottom edge.
	let scrolled = $state(false);
	let progress = $state(0);

	function onScroll() {
		const root = document.documentElement;
		const max = root.scrollHeight - root.clientHeight;
		scrolled = root.scrollTop > 16;
		progress = max > 0 ? Math.min(1, root.scrollTop / max) : 0;
	}
</script>

<svelte:window onscroll={onScroll} />

<svelte:head>
	<link rel="icon" href={favicon} />

	<!--
		Only site-wide, page-independent tags live here (favicon, the
		business's JSON-LD, the shared footer script). title/description/
		canonical/OG are per-page now (see +page.svelte) -- now that there's
		more than one route (/, /contact), a single hardcoded canonical/OG
		set here would just be wrong on every page but the homepage.
	-->
	<script type="application/ld+json">
	{
		"@context": "https://schema.org",
		"@type": "LocalBusiness",
		"name": "BBSystems.US",
		"image": "https://bbsystems.us/images/logo.png",
		"url": "https://bbsystems.us/",
		"telephone": "+12602481269",
		"email": "support@bbsystems.us",
		"address": {
			"@type": "PostalAddress",
			"streetAddress": "820 W Tower St",
			"addressLocality": "Pierceton",
			"addressRegion": "IN",
			"postalCode": "46562",
			"addressCountry": "US"
		},
		"areaServed": "On-site within 90 miles of Pierceton, IN; remote IT support nationwide",
		"sameAs": ["https://www.google.com/maps/search/?api=1&query=BBSystems.US+820+W+Tower+St+Pierceton+IN+46562"]
	}
	</script>

	<script type="module" src="https://cdn.jsdelivr.net/gh/rh7112/hurd-footer@main/hurd-footer.js"></script>

	<!-- Cloudflare Web Analytics -- token hardcoded, a public client-side
		value by design. static/_headers' CSP allows both
		static.cloudflareinsights.com (script-src) and
		cloudflareinsights.com (connect-src, the reporting endpoint) --
		missing either one fails silently with zero visits ever showing
		up (ryans-portfolio#95). -->
	<script
		type="module"
		src="https://static.cloudflareinsights.com/beacon.min.js"
		data-cf-beacon={JSON.stringify({ token: 'a9e412a3917645aebfc610e0cb089892' })}
	></script>
</svelte:head>

<div class="flex min-h-screen flex-col bg-slate-950 text-slate-100">
	<header
		class="sticky top-0 z-50 border-b border-slate-800 bg-slate-950/90 backdrop-blur transition-shadow {scrolled
			? 'shadow-lg shadow-black/40'
			: ''}"
	>
		<div
			class="pointer-events-none absolute inset-x-0 bottom-0 h-0.5 origin-left bg-gradient-to-r from-cyan-400 to-purple-500"
			style="transform: scaleX({progress})"
			aria-hidden="true"
		></div>
		<div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3 sm:px-6">
			<a href="/" class="flex items-center gap-3">
				<img src="/images/logo.png" alt="BBSystems.US logo" class="h-10 w-10 object-contain" />
				<span class="text-lg font-bold tracking-tight text-white">BBSystems<span class="text-cyan-400">.US</span></span>
			</a>

			<nav class="hidden items-center gap-8 text-sm font-medium text-slate-300 md:flex">
				<a href="/#services" class="transition hover:text-cyan-400">Services</a>
				<a href="/#builds" class="transition hover:text-cyan-400">Builds</a>
				<a href="/#service-area" class="transition hover:text-cyan-400">Service Area</a>
				<a href="/contact" class="transition hover:text-cyan-400">Contact</a>
				<a
					href="https://raffle.bbsystems.us"
					class="rounded-full bg-gradient-to-r from-red-500 to-green-500 px-3 py-1 font-semibold text-white transition hover:brightness-110"
				>
					PC Raffle
				</a>
			</nav>

			<div class="hidden items-center gap-3 md:flex">
				<a
					href="/contact"
					class="rounded-full border border-slate-700 px-4 py-2 text-sm font-semibold text-slate-100 transition hover:border-cyan-400 hover:text-cyan-400"
				>
					Contact Us
				</a>
				<a
					href="/#contact"
					class="rounded-full bg-cyan-500 px-4 py-2 text-sm font-semibold text-slate-950 transition hover:bg-cyan-400"
				>
					Request an Appointment
				</a>
			</div>

			<button
				class="text-slate-200 md:hidden"
				aria-label="Toggle menu"
				aria-expanded={navOpen}
				onclick={() => (navOpen = !navOpen)}
			>
				<svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
					{#if navOpen}
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
					{:else}
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
					{/if}
				</svg>
			</button>
		</div>

		{#if navOpen}
			<nav class="flex flex-col gap-1 border-t border-slate-800 bg-slate-950 px-4 py-3 text-sm font-medium text-slate-300 md:hidden">
				<a href="/#services" class="rounded px-2 py-2 hover:bg-slate-900" onclick={() => (navOpen = false)}>Services</a>
				<a href="/#builds" class="rounded px-2 py-2 hover:bg-slate-900" onclick={() => (navOpen = false)}>Builds</a>
				<a href="/#service-area" class="rounded px-2 py-2 hover:bg-slate-900" onclick={() => (navOpen = false)}>Service Area</a>
				<a href="/contact" class="rounded px-2 py-2 hover:bg-slate-900" onclick={() => (navOpen = false)}>Contact</a>
				<a
					href="https://raffle.bbsystems.us"
					class="rounded bg-gradient-to-r from-red-500 to-green-500 px-2 py-2 font-semibold text-white"
					onclick={() => (navOpen = false)}
				>
					PC Raffle
				</a>
				<a href="tel:{phoneHref}" class="mt-2 rounded-full bg-cyan-500 px-4 py-2 text-center font-semibold text-slate-950">
					Call/Text {phoneDisplay}
				</a>
				<a
					href="/contact"
					class="rounded-full border border-slate-700 px-4 py-2 text-center font-semibold text-slate-100"
					onclick={() => (navOpen = false)}
				>
					Contact Us
				</a>
			</nav>
		{/if}
	</header>

	<main class="flex-1">
		{@render children()}
	</main>

	<div class="relative overflow-hidden bg-slate-950">
	<canvas
		use:circuitFooter
		class="pointer-events-none absolute inset-0 h-full w-full"
		aria-hidden="true"
	></canvas>
	<footer class="relative border-t border-slate-800">
		<div class="relative mx-auto grid max-w-6xl gap-8 px-4 py-12 sm:px-6 md:grid-cols-3">
			<div>
				<div class="flex items-center gap-3">
					<img src="/images/logo.png" alt="BBSystems.US logo" class="h-9 w-9 object-contain" />
					<span class="text-lg font-bold text-white">BBSystems.US</span>
				</div>
				<p class="mt-3 text-sm text-slate-400">
					IT consulting, PC repair, and custom Bully Built computers. Request an appointment to get started, or
					reach out with any questions.
				</p>
			</div>

			<div class="text-sm text-slate-400">
				<h3 class="mb-3 text-xs font-semibold tracking-wide text-slate-200 uppercase">Contact</h3>
				<ul class="space-y-2">
					<li>
						<a href="tel:{phoneHref}" class="transition hover:text-cyan-400">Call: {phoneDisplay}</a>
					</li>
					<li>
						<a href="sms:{phoneHref}" class="transition hover:text-cyan-400">Text: {phoneDisplay}</a>
					</li>
					<li>
						<a href="mailto:{emailAddress}" class="transition hover:text-cyan-400">Email: {emailAddress}</a>
					</li>
					<li>
						<a
							href="https://maps.app.goo.gl/hNE1DM1Uy4cAfbpw7"
							target="_blank"
							rel="noopener noreferrer"
							class="transition hover:text-cyan-400"
						>
							820 W Tower St, Pierceton, IN 46562
						</a>
					</li>
				</ul>
			</div>

			<div class="text-sm text-slate-400">
				<h3 class="mb-3 text-xs font-semibold tracking-wide text-slate-200 uppercase">Service Area</h3>
				<ul class="space-y-2">
					<li>On-site: within a 90-mile radius</li>
					<li>Remote support: anywhere in the USA</li>
				</ul>
			</div>
		</div>
	</footer>

	<!-- Copyright/company name shown here, not duplicated above -- hurd-footer
		 auto-renders "© <year> <tagline>", which already covers what a
		 separate "© year BBSystems.US. All rights reserved." bar here used
		 to repeat. -->
	<hurd-footer class="relative block" tagline="BBSystems.US — IT Consulting, PC Repair & Custom Computers"></hurd-footer>
	</div>
</div>
