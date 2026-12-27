<script lang="ts">
	import { base } from '$app/paths';
	import {
		IconBolt,
		IconCheck,
		IconCpu,
		IconDownload,
		IconEye,
		IconEyeOff,
		IconGitBranch,
		IconRoute,
		IconSearch,
		IconServer,
		IconShieldCheck,
		IconUser,
		IconX
	} from '@tabler/icons-svelte';
	import { gameCategories, gameProfiles, type GameCategory } from '$lib/games';

	let heroCanvas = $state<HTMLCanvasElement | null>(null);
	let searchQuery = $state('');
	let selectedCategory = $state<GameCategory>('All');
	let visibleCount = $state(24);
	let simPaths = $state<1 | 2 | 3>(2);
	let authOpen = $state(false);
	let authMode = $state<'signup' | 'login'>('signup');
	let showPassword = $state(false);
	let signedInUser = $state<{ username: string; email: string } | null>(null);
	let authError = $state('');
	let authForm = $state({
		username: '',
		email: '',
		password: '',
		agreeTerms: false
	});

	function assetUrl(path: string): string {
		return path.startsWith('/') ? `${base}${path}` : path;
	}

	let filteredGames = $derived.by(() => {
		const q = searchQuery.trim().toLowerCase();
		return gameProfiles.filter((g) => {
			const matchCat = selectedCategory === 'All' || g.category === selectedCategory;
			if (!matchCat) return false;
			if (!q) return true;
			return (
				g.name.toLowerCase().includes(q) ||
				g.region.toLowerCase().includes(q) ||
				g.category.toLowerCase().includes(q)
			);
		});
	});

	let shownGames = $derived(filteredGames.slice(0, visibleCount));

	let simStats = $derived.by(() => {
		if (simPaths === 1) return { rtt: '28.4 ms', jitter: '4.1 ms', loss: '1.2%', gain: '−14 ms vs ISP' };
		if (simPaths === 2) return { rtt: '15.2 ms', jitter: '0.8 ms', loss: '0.0%', gain: '−27 ms vs ISP' };
		return { rtt: '13.9 ms', jitter: '0.4 ms', loss: '0.0%', gain: '−29 ms vs ISP' };
	});

	function submitWebAuth(e: SubmitEvent) {
		e.preventDefault();
		authError = '';
		if (authMode === 'signup') {
			if (!authForm.agreeTerms) {
				authError = 'Please agree to the Terms of Service and Privacy Policy.';
				return;
			}
			if (authForm.password.length < 8) {
				authError = 'Password must be at least 8 characters long.';
				return;
			}
		}
		const clean = (authForm.username || authForm.email.split('@')[0] || 'Player').replace(/^@/, '');
		signedInUser = { username: clean, email: authForm.email };
		authOpen = false;
		authForm.password = '';
	}

	$effect(() => {
		const canvas = heroCanvas;
		if (!canvas) return;
		const ctx = canvas.getContext('2d');
		if (!ctx) return;

		const W = 320;
		const H = 180;
		canvas.width = W;
		canvas.height = H;

		const bayer = [
			0, 8, 2, 10,
			12, 4, 14, 6,
			3, 11, 1, 9,
			15, 7, 13, 5
		];

		const stars: { x: number; y: number; phase: number; speed: number; peak: number }[] = [];
		let seed = 2026;
		const rand = () => {
			seed = (seed * 1664525 + 1013904223) >>> 0;
			return seed / 4294967296;
		};
		for (let i = 0; i < 85; i++) {
			stars.push({
				x: Math.floor(rand() * W),
				y: Math.floor(rand() * H),
				phase: rand() * Math.PI * 2,
				speed: 0.5 + rand() * 1.1,
				peak: 0.18 + rand() * 0.45
			});
		}

		const img = ctx.createImageData(W, H);
		const data = img.data;
		let raf = 0;
		let last = 0;

		const render = (now: number) => {
			raf = requestAnimationFrame(render);
			if (now - last < 42) return;
			last = now;
			const t = now * 0.00045;
			const cx = W * 0.74 + Math.sin(t * 0.7) * 6;
			const cy = H * 0.38 + Math.cos(t * 0.5) * 4;

			for (let y = 0; y < H; y++) {
				const ny = y / H;
				const horizon = Math.max(0, (ny - 0.55) / 0.45) * 0.2;
				for (let x = 0; x < W; x++) {
					const dx = (x - cx) / (W * 0.34);
					const dy = (y - cy) / (H * 0.54);
					const dist = Math.sqrt(dx * dx + dy * dy);
					const halo = Math.max(0, 1 - dist) * 0.34;
					const wave = (Math.sin(x * 0.045 + t * 1.2) * Math.cos(y * 0.055 - t * 0.9) + 1) * 0.03;
					const intensity = Math.min(1, halo + horizon + wave);
					const threshold = (bayer[(y & 3) * 4 + (x & 3)] + 0.5) / 16;
					const idx = (y * W + x) * 4;
					if (intensity > threshold) {
						data[idx] = 205;
						data[idx + 1] = 228;
						data[idx + 2] = 250;
						data[idx + 3] = 28;
					} else {
						data[idx] = 10;
						data[idx + 1] = 10;
						data[idx + 2] = 12;
						data[idx + 3] = 255;
					}
				}
			}

			for (const s of stars) {
				const twinkle = (Math.sin(now * 0.0014 * s.speed + s.phase) + 1) * 0.5;
				const alpha = Math.round(twinkle * s.peak * 255);
				if (alpha > 18) {
					const idx = (s.y * W + s.x) * 4;
					data[idx] = 224;
					data[idx + 1] = 242;
					data[idx + 2] = 254;
					data[idx + 3] = Math.min(255, alpha);
				}
			}

			ctx.putImageData(img, 0, 0);
		};

		raf = requestAnimationFrame(render);
		return () => cancelAnimationFrame(raf);
	});
</script>

<div class="web-shell">
	<!-- Luduvo-style Borderless Top Navigation Bar -->
	<header class="topnav">
		<div class="topnav-inner">
			<div class="topnav-left">
				<a href="#top" class="brand-btn" aria-label="Vynx">
					<img src={assetUrl('/vynx-icon.png')} alt="Vynx" class="brand-logo" />
				</a>
				<nav class="nav-links" aria-label="Primary">
					<a href="#top" class="nav-link" data-active="true">Home</a>
					<a href="#multipath" class="nav-link">Multipath</a>
					<a href="#games" class="nav-link">Games ({gameProfiles.length})</a>
					<a href="#download" class="nav-link">Download</a>
				</nav>
			</div>

			<div class="topnav-center">
				<div class="web-topnav-search-box">
					<input
						type="search"
						class="web-topnav-search-input"
						placeholder="Search 149 supported games"
						bind:value={searchQuery}
						onfocus={() => {
							document.getElementById('games')?.scrollIntoView({ behavior: 'smooth' });
						}}
						aria-label="Search supported games"
					/>
					<a href="#games" class="web-topnav-search-submit" aria-label="Search">
						<IconSearch size={16} stroke={2} />
					</a>
				</div>
			</div>

			<div class="topnav-right">
				{#if signedInUser}
					<div class="user-chip">
						<span class="avatar-circle"><IconUser size={15} /></span>
						<span>{signedInUser.username}</span>
					</div>
				{:else}
					<button
						type="button"
						class="nav-link"
						onclick={() => {
							authMode = 'login';
							authOpen = true;
						}}
					>
						Log In
					</button>
					<button
						type="button"
						class="ui-button"
						data-slot="button"
						data-variant="action"
						onclick={() => {
							authMode = 'signup';
							authOpen = true;
						}}
					>
						Sign Up
					</button>
				{/if}
			</div>
		</div>
	</header>

	<!-- Full-Bleed Bayer-Dithered Hero + Upper-Body Mascot -->
	<section id="top" class="hero">
		<canvas bind:this={heroCanvas} class="hero-canvas" aria-hidden="true"></canvas>

		<div class="hero-grid">
			<div class="hero-copy">
				<span class="ui-badge" data-tone="live">RUST MULTIPATH ENGINE · WINDOWS DESKTOP</span>
				<h1>Lower ping. Zero packet loss. Built for competitive play.</h1>
				<p class="hero-sub">
					Vynx duplicates your game's UDP frames across multiple low-jitter edge relays
					simultaneously, deduplicating in O(1) with zero-RTT XOR error recovery and seamless
					mid-match failover.
				</p>

				<div class="hero-cta-row">
					<a href="#download" class="ui-button" data-slot="button" data-variant="action">
						<IconDownload size={16} />
						Download Vynx for Windows
					</a>
					<button
						type="button"
						class="ui-button"
						data-slot="button"
						onclick={() => {
							authMode = 'signup';
							authOpen = true;
						}}
					>
						Create Free Account
					</button>
				</div>

				<div class="hero-stats tabular-nums">
					<div class="stat-box">
						<span>Supported Games</span>
						<strong>{gameProfiles.length}</strong>
					</div>
					<div class="stat-box">
						<span>Desktop Footprint</span>
						<strong>~8.5 MB</strong>
					</div>
					<div class="stat-box">
						<span>Packet Recovery</span>
						<strong>Zero-RTT FEC</strong>
					</div>
				</div>
			</div>

			<div class="hero-mascot-wrap">
				<img src={assetUrl('/vynx-mascot.png')} alt="Vynx Mascot" class="hero-mascot" />
				<div class="mascot-fade" aria-hidden="true"></div>
			</div>
		</div>
	</section>

	<main class="web-main">
		<!-- Interactive Multipath Architecture Section -->
		<section id="multipath" class="section">
			<div class="section-head">
				<div>
					<h2>Adaptive Multipath Engine</h2>
					<p class="muted">Compare single-path vs simultaneous 2× and 3× relay routing.</p>
				</div>

				<div class="preset-group">
					{#each [1, 2, 3] as const as count}
						<button
							type="button"
							class="preset-btn"
							data-active={simPaths === count}
							onclick={() => (simPaths = count)}
						>
							{count}× {count === 1 ? 'Single' : count === 2 ? 'Dual Path' : 'Tri-Path'}
						</button>
					{/each}
				</div>
			</div>

			<div class="sim-strip tabular-nums">
				<div class="sim-metric">
					<span>Effective RTT</span>
					<strong>{simStats.rtt}</strong>
				</div>
				<div class="sim-metric">
					<span>RFC 3550 Jitter</span>
					<strong>{simStats.jitter}</strong>
				</div>
				<div class="sim-metric">
					<span>Packet Loss</span>
					<strong>{simStats.loss}</strong>
				</div>
				<div class="sim-metric">
					<span>Route Gain</span>
					<strong class="ice-text">{simStats.gain}</strong>
				</div>
			</div>

			<div class="card-grid">
				<div class="feature-card">
					<div class="card-icon"><IconGitBranch size={24} /></div>
					<h3>Simultaneous Multipath UDP</h3>
					<p class="card-desc">
						Dispatches duplicate UDP frames across top-scored edge relays at once and forwards the
						first arriving copy via a 256-packet sliding-window deduplicator.
					</p>
				</div>

				<div class="feature-card">
					<div class="card-icon"><IconShieldCheck size={24} /></div>
					<h3>Zero-RTT XOR FEC</h3>
					<p class="card-desc">
						Recovers dropped packets inline with lightweight XOR parity payloads before they cause
						rubberbanding or hit-registration desync.
					</p>
				</div>

				<div class="feature-card">
					<div class="card-icon"><IconRoute size={24} /></div>
					<h3>Hysteresis Auto-Failover</h3>
					<p class="card-desc">
						Continuously ranks every relay using EWMA RTT + 2.5× jitter + rolling loss and switches
						paths seamlessly mid-match without flapping.
					</p>
				</div>

				<div class="feature-card">
					<div class="card-icon"><IconBolt size={24} /></div>
					<h3>PC Boost &amp; TCPNoDelay</h3>
					<p class="card-desc">
						Built-in Windows stack optimizations, RAM standby cleaner, and low-RTT DNS resolver
						switching in one lightweight native shell.
					</p>
				</div>

				<div class="feature-card">
					<div class="card-icon"><IconServer size={24} /></div>
					<h3>Self-Hostable `vynx-relay`</h3>
					<p class="card-desc">
						Deploy your own Rust UDP edge relay daemon on any VPS (Hetzner, Vultr, OVH) and connect
						directly from Vynx Settings.
					</p>
				</div>

				<div class="feature-card">
					<div class="card-icon"><IconCpu size={24} /></div>
					<h3>Native Tauri v2 + Rust</h3>
					<p class="card-desc">
						No Electron bloat. Compiles down to an ~8.5 MB standalone Windows executable that idles
						quietly in the background while you play.
					</p>
				</div>
			</div>
		</section>

		<!-- Full 149-Game Searchable Library -->
		<section id="games" class="section">
			<div class="section-head">
				<div>
					<h2>Supported Game Library</h2>
					<p class="muted">
						Showing {shownGames.length} of {filteredGames.length} games ({gameProfiles.length} total)
					</p>
				</div>
			</div>

			<div class="preset-group category-wrap">
				{#each gameCategories as cat}
					<button
						type="button"
						class="preset-btn"
						data-active={selectedCategory === cat}
						onclick={() => {
							selectedCategory = cat;
							visibleCount = 24;
						}}
					>
						{cat}
					</button>
				{/each}
			</div>

			<div class="game-shelf">
				{#each shownGames as game (game.name)}
					<div class="game-tile">
						<div class="game-art">
							<img src={assetUrl(game.image)} alt={game.name} loading="lazy" />
						</div>
						<div class="game-info">
							<strong class="game-name">{game.name}</strong>
							<span class="game-sub muted">{game.protocol}</span>
						</div>
					</div>
				{/each}
			</div>

			{#if visibleCount < filteredGames.length}
				<div class="load-more-row">
					<button
						type="button"
						class="ui-button"
						data-slot="button"
						onclick={() => (visibleCount += 36)}
					>
						Load More Games ({filteredGames.length - visibleCount} remaining)
					</button>
				</div>
			{/if}
		</section>

		<!-- Download CTA -->
		<section id="download" class="download-banner">
			<div class="download-copy">
				<h2>Ready to lock your route?</h2>
				<p class="muted">
					Download the standalone Windows desktop client (`vynx-desktop.exe`) or deploy your own
					`vynx-relay` edge server in seconds.
				</p>
			</div>
			<div class="download-actions">
				<button
					type="button"
					class="ui-button"
					data-slot="button"
					data-variant="action"
					onclick={() => {
						authMode = 'signup';
						authOpen = true;
					}}
				>
					<IconDownload size={16} />
					Get Vynx Desktop (Win 10/11)
				</button>
			</div>
		</section>
	</main>

	<footer class="web-footer">
		<div class="footer-inner">
			<div class="footer-brand">
				<img src={assetUrl('/vynx-icon.png')} alt="Vynx" class="brand-logo" />
				<span>Vynx Multipath Optimizer</span>
			</div>
			<span class="muted">Built with SvelteKit, Lightning CSS, Tauri v2 &amp; Rust</span>
		</div>
	</footer>
</div>

<!-- Web Sign Up / Log In Modal -->
{#if authOpen}
	<div class="modal-backdrop" role="dialog" aria-modal="true">
		<div class="modal-card">
			<button type="button" class="modal-close" onclick={() => (authOpen = false)} aria-label="Close">
				<IconX size={16} />
			</button>

			<div class="modal-head">
				<img src={assetUrl('/vynx-icon.png')} alt="Vynx" class="brand-logo" />
				<h2>{authMode === 'signup' ? 'Create a Vynx account' : 'Log in to Vynx'}</h2>
			</div>

			{#if authError}
				<div class="auth-error">{authError}</div>
			{/if}

			<form class="auth-form" onsubmit={submitWebAuth}>
				{#if authMode === 'signup'}
					<label class="auth-field">
						<span>Username</span>
						<input
							class="auth-input"
							type="text"
							placeholder="Enter your preferred username"
							required
							bind:value={authForm.username}
						/>
					</label>
				{/if}

				<label class="auth-field">
					<span>Email</span>
					<input
						class="auth-input"
						type="email"
						placeholder="Enter your email"
						required
						bind:value={authForm.email}
					/>
				</label>

				<label class="auth-field">
					<span>Password</span>
					<div class="auth-pass-wrap">
						<input
							class="auth-input auth-pass-input"
							type={showPassword ? 'text' : 'password'}
							placeholder="Enter your password"
							required
							bind:value={authForm.password}
						/>
						<button
							type="button"
							class="pass-eye"
							onclick={() => (showPassword = !showPassword)}
							aria-label="Toggle password visibility"
						>
							{#if showPassword}
								<IconEyeOff size={16} />
							{:else}
								<IconEye size={16} />
							{/if}
						</button>
					</div>
				</label>

				{#if authMode === 'signup'}
					<button
						type="button"
						class="auth-check-row"
						onclick={() => (authForm.agreeTerms = !authForm.agreeTerms)}
					>
						<span class="sq-toggle" data-on={authForm.agreeTerms}>
							<span class="sq-knob"></span>
						</span>
						<span class="muted">I agree to the Terms of Service and Privacy Policy.</span>
					</button>
				{/if}

				<button type="submit" class="ui-button full-btn" data-slot="button" data-variant="action">
					<IconCheck size={16} />
					{authMode === 'signup' ? 'Create an account' : 'Log In'}
				</button>
			</form>

			<p class="auth-switch">
				{#if authMode === 'signup'}
					Already have an account?
					<button type="button" class="switch-link" onclick={() => (authMode = 'login')}>
						Log In
					</button>
				{:else}
					Don't have an account?
					<button type="button" class="switch-link" onclick={() => (authMode = 'signup')}>
						Sign Up
					</button>
				{/if}
			</p>
		</div>
	</div>
{/if}

<style>
	.web-shell {
		min-height: 100vh;
		background: var(--bg);
		color: var(--fg);
	}

	.topnav {
		position: sticky;
		top: 0;
		z-index: 30;
		height: 3.75rem;
		background: rgba(17, 17, 17, 0.92);
		backdrop-filter: blur(12px);
		display: flex;
		align-items: center;
		padding: 0 1.5rem;
	}

	.topnav-inner {
		max-width: 1180px;
		width: 100%;
		margin: 0 auto;
		display: grid;
		grid-template-columns: auto minmax(200px, 320px) auto;
		align-items: center;
		gap: 1.5rem;
	}

	.topnav-left {
		display: flex;
		align-items: center;
		gap: 1.4rem;
	}

	.brand-btn {
		display: inline-flex;
		align-items: center;
	}

	.brand-logo {
		width: 24px;
		height: 24px;
		object-fit: contain;
	}

	.nav-links {
		display: flex;
		align-items: center;
		gap: 1.15rem;
	}

	.nav-link {
		background: transparent;
		color: var(--fg-muted);
		text-decoration: none;
		font-size: 13.5px;
		font-weight: 500;
		cursor: pointer;
		transition: color var(--transition-fast);
	}

	.nav-link:hover,
	.nav-link[data-active='true'] {
		color: #ffffff;
	}

	.topnav-center {
		display: flex;
		justify-content: center;
	}

	.web-topnav-search-box {
		border-radius: var(--radius);
		background-color: color-mix(in oklab, var(--foreground) 7%, var(--card));
		width: 100%;
		height: 2.5rem;
		color: var(--foreground);
		transition:
			background-color 0.15s var(--ease-in-out),
			box-shadow 0.15s var(--ease-in-out);
		align-items: center;
		padding-left: 0.875rem;
		padding-right: 0.25rem;
		display: flex;
	}

	.web-topnav-search-box:hover {
		background-color: color-mix(in oklab, var(--foreground) 10%, var(--card));
	}

	.web-topnav-search-box:focus-within {
		background-color: var(--background);
		box-shadow: 0 0 0 2px var(--ring);
	}

	.web-topnav-search-input {
		min-width: 0;
		color: var(--foreground);
		font-size: 0.875rem;
		background: transparent;
		border: 0;
		outline: none;
		flex: auto;
	}

	.web-topnav-search-input::placeholder {
		color: color-mix(in oklab, var(--foreground) 58%, var(--card));
	}

	.web-topnav-search-input::-webkit-search-cancel-button {
		display: none;
	}

	.web-topnav-search-submit {
		width: 2rem;
		height: 2rem;
		border-radius: var(--radius-xs);
		color: color-mix(in oklab, var(--foreground) 58%, var(--card));
		display: inline-flex;
		align-items: center;
		justify-content: center;
	}

	.topnav-right {
		display: flex;
		align-items: center;
		justify-content: flex-end;
		gap: 0.9rem;
	}

	.user-chip {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 13.5px;
		font-weight: 500;
	}

	.avatar-circle {
		width: 28px;
		height: 28px;
		border-radius: 999px;
		background: var(--surface-3);
		display: grid;
		place-items: center;
	}

	/* Hero */
	.hero {
		position: relative;
		overflow: hidden;
		min-height: 560px;
		display: flex;
		align-items: stretch;
	}

	.hero-canvas {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		image-rendering: pixelated;
		pointer-events: none;
		z-index: 0;
	}

	.hero-grid {
		position: relative;
		z-index: 2;
		max-width: 1180px;
		width: 100%;
		margin: 0 auto;
		padding: 3.5rem 1.5rem 0;
		display: grid;
		grid-template-columns: 1.15fr 0.95fr;
		gap: 2rem;
		align-items: center;
	}

	@media (max-width: 900px) {
		.topnav-inner {
			grid-template-columns: auto 1fr auto;
		}
		.topnav-center {
			display: none;
		}
		.hero-grid {
			grid-template-columns: 1fr;
			padding-bottom: 3rem;
		}
		.hero-mascot-wrap {
			display: none;
		}
	}

	.hero-copy {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 1.15rem;
		padding-bottom: 3.5rem;
	}

	h1 {
		font-size: clamp(2.1rem, 4vw, 3.1rem);
		font-weight: 700;
		letter-spacing: -0.03em;
		line-height: 1.08;
	}

	.hero-sub {
		max-width: 540px;
		font-size: 15px;
		color: var(--fg-muted);
		line-height: 1.6;
	}

	.hero-cta-row {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		flex-wrap: wrap;
	}

	.hero-cta-row a {
		text-decoration: none;
	}

	.hero-stats {
		display: flex;
		gap: 0.75rem;
		flex-wrap: wrap;
		margin-top: 0.5rem;
	}

	.stat-box {
		background: rgba(18, 18, 20, 0.85);
		border-radius: var(--radius);
		padding: 0.7rem 1rem;
		display: flex;
		flex-direction: column;
		gap: 0.15rem;
	}

	.stat-box span {
		font-size: 11px;
		color: var(--fg-muted);
	}

	.stat-box strong {
		font-size: 1.05rem;
		font-weight: 600;
	}

	.hero-mascot-wrap {
		position: relative;
		height: 540px;
		overflow: hidden;
		display: flex;
		align-items: flex-end;
		justify-content: center;
	}

	.hero-mascot {
		height: 920px;
		width: auto;
		max-width: none;
		margin-bottom: -410px;
		object-fit: contain;
		filter: drop-shadow(0 14px 36px rgba(186, 230, 253, 0.14));
		user-select: none;
		pointer-events: none;
	}

	.mascot-fade {
		position: absolute;
		inset: auto 0 0 0;
		height: 22%;
		background: linear-gradient(to top, #0a0a0a 0%, transparent 100%);
		pointer-events: none;
	}

	/* Main Sections */
	.web-main {
		max-width: 1180px;
		width: 100%;
		margin: 0 auto;
		padding: 3rem 1.5rem 4rem;
		display: flex;
		flex-direction: column;
		gap: 4rem;
	}

	.section {
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.section-head {
		display: flex;
		align-items: flex-end;
		justify-content: space-between;
		gap: 1rem;
		flex-wrap: wrap;
	}

	h2 {
		font-size: 1.55rem;
		font-weight: 700;
		letter-spacing: -0.02em;
	}

	h3 {
		font-size: 15px;
		font-weight: 600;
	}

	.preset-group {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
	}

	.category-wrap {
		flex-wrap: wrap;
	}

	.preset-btn {
		height: 36px;
		padding: 0 0.95rem;
		border-radius: var(--radius-xs);
		background: var(--surface-2);
		color: var(--fg-muted);
		font-size: 13px;
		font-weight: 500;
		cursor: pointer;
		transition:
			background var(--transition-fast),
			color var(--transition-fast);
	}

	.preset-btn:hover {
		background: var(--surface-3);
		color: var(--fg);
	}

	.preset-btn[data-active='true'] {
		background: rgba(186, 230, 253, 0.16);
		color: #eef8ff;
		font-weight: 600;
	}

	.sim-strip {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 0.75rem;
	}

	@media (max-width: 720px) {
		.sim-strip {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	.sim-metric {
		background: #131315;
		border-radius: var(--radius-md);
		padding: 1rem 1.15rem;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.sim-metric span {
		font-size: 11.5px;
		color: var(--fg-muted);
	}

	.sim-metric strong {
		font-size: 1.25rem;
		font-weight: 700;
	}

	.ice-text {
		color: #cfe8ff;
	}

	.card-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 0.9rem;
	}

	@media (max-width: 900px) {
		.card-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 600px) {
		.card-grid {
			grid-template-columns: 1fr;
		}
	}

	.feature-card {
		background: linear-gradient(180deg, #141417 0%, #111114 100%);
		border-radius: var(--radius-md);
		padding: 1.25rem;
		display: flex;
		flex-direction: column;
		gap: 0.7rem;
	}

	.card-icon {
		color: #cfe8ff;
	}

	.card-desc {
		font-size: 13px;
		color: var(--fg-muted);
		line-height: 1.55;
	}

	.game-shelf {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(145px, 1fr));
		gap: 0.95rem;
	}

	.game-tile {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		transition: transform var(--transition-fast);
	}

	.game-tile:hover {
		transform: translateY(-3px);
	}

	.game-art {
		aspect-ratio: 3 / 4;
		width: 100%;
		border-radius: var(--radius-md);
		background: var(--surface-2);
		overflow: hidden;
	}

	.game-art img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
	}

	.game-info {
		display: flex;
		flex-direction: column;
		gap: 0.1rem;
	}

	.game-name {
		font-size: 13.5px;
		font-weight: 600;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.game-sub {
		font-size: 12px;
	}

	.load-more-row {
		display: flex;
		justify-content: center;
		margin-top: 0.5rem;
	}

	.download-banner {
		background:
			radial-gradient(circle at 80% 50%, rgba(186, 230, 253, 0.12), transparent 55%),
			#121215;
		border-radius: 12px;
		padding: 2.25rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
		flex-wrap: wrap;
	}

	.download-copy {
		max-width: 560px;
		display: flex;
		flex-direction: column;
		gap: 0.45rem;
	}

	.web-footer {
		padding: 2rem 1.5rem;
		background: #0d0d0f;
	}

	.footer-inner {
		max-width: 1180px;
		margin: 0 auto;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		flex-wrap: wrap;
		font-size: 13px;
	}

	.footer-brand {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		font-weight: 600;
	}

	/* Auth Modal */
	.modal-backdrop {
		position: fixed;
		inset: 0;
		background: rgba(0, 0, 0, 0.72);
		backdrop-filter: blur(8px);
		display: grid;
		place-items: center;
		padding: 1rem;
		z-index: 60;
	}

	.modal-card {
		position: relative;
		width: 100%;
		max-width: 400px;
		border-radius: 12px;
		background: #121214;
		padding: 1.75rem;
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.modal-close {
		position: absolute;
		top: 0.9rem;
		right: 0.9rem;
		width: 30px;
		height: 30px;
		border-radius: 6px;
		background: transparent;
		color: var(--fg-muted);
		display: grid;
		place-items: center;
		cursor: pointer;
	}

	.modal-close:hover {
		background: var(--surface-2);
		color: #ffffff;
	}

	.modal-head {
		display: flex;
		flex-direction: column;
		gap: 0.6rem;
	}

	.auth-error {
		padding: 0.6rem 0.75rem;
		border-radius: 6px;
		background: rgba(239, 68, 68, 0.14);
		color: #fca5a5;
		font-size: 12.5px;
	}

	.auth-form {
		display: flex;
		flex-direction: column;
		gap: 0.85rem;
	}

	.auth-field {
		display: flex;
		flex-direction: column;
		gap: 0.35rem;
		font-size: 12.5px;
		font-weight: 600;
		color: #e4e4e7;
	}

	.auth-input {
		height: 38px;
		width: 100%;
		padding: 0 0.8rem;
		border-radius: 6px;
		background: #18181a;
		color: #ffffff;
		font-size: 13.5px;
		font-weight: 400;
	}

	.auth-input:focus {
		background: #0a0a0a;
		box-shadow: 0 0 0 2px var(--ring);
	}

	.auth-pass-wrap {
		position: relative;
		display: flex;
		align-items: center;
	}

	.auth-pass-input {
		padding-right: 2.5rem;
	}

	.pass-eye {
		position: absolute;
		right: 0.4rem;
		width: 30px;
		height: 30px;
		background: transparent;
		color: var(--fg-muted);
		display: grid;
		place-items: center;
		cursor: pointer;
	}

	.auth-check-row {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		background: transparent;
		text-align: left;
		font-size: 12.5px;
		cursor: pointer;
	}

	.sq-toggle {
		width: 18px;
		height: 18px;
		border-radius: 5px;
		border: 2px solid #4c4c54;
		display: inline-grid;
		place-items: center;
		flex-shrink: 0;
	}

	.sq-toggle[data-on='true'] {
		border-color: #e0f2fe;
	}

	.sq-knob {
		width: 8px;
		height: 8px;
		border-radius: 2px;
		background: #e0f2fe;
		transform: scale(0);
		transition: transform 0.14s var(--ease-in-out);
	}

	.sq-toggle[data-on='true'] .sq-knob {
		transform: scale(1);
	}

	.full-btn {
		width: 100%;
	}

	.auth-switch {
		text-align: center;
		font-size: 12.5px;
		color: var(--fg-muted);
	}

	.switch-link {
		background: transparent;
		color: #ffffff;
		font-weight: 600;
		cursor: pointer;
		margin-left: 0.25rem;
	}
</style>
