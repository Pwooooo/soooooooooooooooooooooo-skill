<script lang="ts">
	import { base } from '$app/paths';
	import {
		IconBell,
		IconBolt,
		IconBrandApple,
		IconBrandWindows,
		IconCheck,
		IconCpu,
		IconDownload,
		IconEye,
		IconEyeOff,
		IconGitBranch,
		IconPlus,
		IconRoute,
		IconSearch,
		IconServer,
		IconShieldCheck,
		IconTerminal2,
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

	// Interactive peeking app preview cards (just like ExitLag's Connections preview)
	let previewConnections = $state([
		{ id: 'fortnite', name: 'Fortnite', sub: 'Automatic server · 15 ms', image: '/games/fortnite.jpg', enabled: true },
		{ id: 'valorant', name: 'Valorant', sub: 'Frankfurt + Amsterdam · 14 ms', image: '/games/valorant.jpg', enabled: true },
		{ id: 'roblox', name: 'Roblox', sub: 'Optimal edge · 18 ms', image: '/games/roblox.jpg', enabled: true }
	]);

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
		for (let i = 0; i < 80; i++) {
			stars.push({
				x: Math.floor(rand() * W),
				y: Math.floor(rand() * H),
				phase: rand() * Math.PI * 2,
				speed: 0.45 + rand() * 0.9,
				peak: 0.14 + rand() * 0.36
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
			const t = now * 0.0004;
			const cx = W * 0.5 + Math.sin(t * 0.6) * 5;
			const cy = H * 0.24 + Math.cos(t * 0.5) * 3;

			for (let y = 0; y < H; y++) {
				for (let x = 0; x < W; x++) {
					const dx = (x - cx) / (W * 0.36);
					const dy = (y - cy) / (H * 0.52);
					const dist = Math.sqrt(dx * dx + dy * dy);
					const halo = Math.max(0, 1 - dist) * 0.28;
					const wave = (Math.sin(x * 0.04 + t) * Math.cos(y * 0.05 - t * 0.8) + 1) * 0.02;
					const intensity = Math.min(1, halo + wave);
					const threshold = (bayer[(y & 3) * 4 + (x & 3)] + 0.5) / 16;
					const idx = (y * W + x) * 4;
					if (intensity > threshold) {
						data[idx] = 205;
						data[idx + 1] = 228;
						data[idx + 2] = 250;
						data[idx + 3] = 22;
					} else {
						data[idx] = 10;
						data[idx + 1] = 10;
						data[idx + 2] = 11;
						data[idx + 3] = 255;
					}
				}
			}

			for (const s of stars) {
				const twinkle = (Math.sin(now * 0.0013 * s.speed + s.phase) + 1) * 0.5;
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
	<!-- Luduvo-exact Borderless Top Bar (Image 1) -->
	<header class="topnav">
		<div class="topnav-inner">
			<div class="topnav-left">
				<a href="#top" class="brand-btn" aria-label="Vynx">
					<img src={assetUrl('/vynx-icon.png')} alt="Vynx" class="brand-logo" />
				</a>
				<nav class="nav-links" aria-label="Primary">
					<a href="#top" class="nav-link" data-active="true">Home</a>
					<a href="#multipath" class="nav-link">Product</a>
					<a href="#download" class="nav-link">Download</a>
					<a href="#games" class="nav-link">Games</a>
					<a href="#pricing" class="nav-link">Pricing</a>
					<a href="#support" class="nav-link">Support</a>
				</nav>
			</div>

			<div class="topnav-center">
				<div class="web-topnav-search-box">
					<input
						type="search"
						class="web-topnav-search-input"
						placeholder="Search Vynx"
						bind:value={searchQuery}
						onfocus={() => {
							document.getElementById('games')?.scrollIntoView({ behavior: 'smooth' });
						}}
						aria-label="Search Vynx"
					/>
					<a href="#games" class="web-topnav-search-submit" aria-label="Search">
						<IconSearch size={16} stroke={2} />
					</a>
				</div>
			</div>

			<div class="topnav-right">
				{#if signedInUser}
					<span class="stat-item tabular-nums">
						<IconBolt size={14} />
						<span>14</span>
					</span>
					<span class="bell-wrap">
						<IconBell size={17} />
						<span class="notif-badge">2</span>
					</span>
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

	<!-- Centered Hero Stage + Peeking Connections Preview (Image 2) -->
	<section id="top" class="hero-stage">
		<canvas bind:this={heroCanvas} class="hero-canvas" aria-hidden="true"></canvas>

		<!-- Subtle orbital route arcs on left edge -->
		<svg class="orbit-arcs" viewBox="0 0 600 720" fill="none" aria-hidden="true">
			<circle cx="-120" cy="360" r="320" stroke="rgba(186,230,253,0.12)" stroke-width="1" />
			<circle cx="-120" cy="360" r="460" stroke="rgba(186,230,253,0.07)" stroke-width="1" />
			<circle cx="152" cy="192" r="3" fill="#e0f2fe" />
			<circle cx="298" cy="170" r="2.5" fill="#bae6fd" />
		</svg>

		<div class="hero-center">
			<div class="hero-app-badge">
				<img src={assetUrl('/vynx-icon.png')} alt="Vynx" class="hero-app-icon" />
			</div>

			<h1 class="hero-title">
				The real and powerful<br />Game-Changer
			</h1>

			<p class="hero-subtitle">
				Download the new Vynx for <strong>Windows 10</strong> (64-Bit) or higher.
			</p>

			<div class="hero-download-stack">
				<a href="#download" class="ui-button hero-win-btn" data-slot="button" data-variant="action">
					<IconBrandWindows size={17} />
					Download for Windows
				</a>

				<div class="platform-pills">
					<a href="#download" class="platform-pill">
						<IconBrandApple size={15} />
						<span>macOS (Soon)</span>
					</a>
					<a href="#download" class="platform-pill">
						<IconTerminal2 size={15} />
						<span>Linux Relay</span>
					</a>
					<a href="#games" class="platform-pill">
						<IconRoute size={15} />
						<span>{gameProfiles.length} Games</span>
					</a>
				</div>
			</div>

			<!-- Live Peeking App Window Preview ("Connections") -->
			<div class="app-preview">
				<div class="preview-header">
					<span class="preview-title">Connections</span>
					<span class="ui-badge" data-tone="live">MULTIPATH LIVE</span>
				</div>

				<div class="preview-grid">
					{#each previewConnections as item (item.id)}
						<div class="preview-card" data-on={item.enabled}>
							<img src={assetUrl(item.image)} alt={item.name} class="preview-thumb" />
							<div class="preview-info">
								<strong>{item.name}</strong>
								<span>{item.sub}</span>
							</div>
							<button
								type="button"
								class="sq-toggle"
								role="switch"
								aria-checked={item.enabled}
								aria-label={`Toggle ${item.name}`}
								data-on={item.enabled}
								onclick={() => (item.enabled = !item.enabled)}
							>
								<span class="sq-knob"></span>
							</button>
						</div>
					{/each}

					<a href="#games" class="preview-add" aria-label="Browse all 149 games">
						<IconPlus size={20} />
					</a>
				</div>
			</div>
		</div>
	</section>

	<main class="web-main">
		<!-- Multipath Engine Section -->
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

		<!-- Pricing / Tiers -->
		<section id="pricing" class="section">
			<div class="section-head">
				<div>
					<h2>Simple, transparent tiers</h2>
					<p class="muted">Start free or self-host your own edge relays with zero lock-in.</p>
				</div>
			</div>

			<div class="card-grid">
				<div class="feature-card">
					<span class="ui-badge">STARTER</span>
					<h3>Free</h3>
					<p class="price-val">$0 <span class="muted">/ month</span></p>
					<p class="card-desc">PC Boost suite, Network Analyzer, DNS Optimizer, and local `vynx-relay` support.</p>
				</div>

				<div class="feature-card pro-card">
					<span class="ui-badge" data-tone="live">MOST POPULAR</span>
					<h3>Vynx Pro</h3>
					<p class="price-val">$4.99 <span class="muted">/ month</span></p>
					<p class="card-desc">Full 2× &amp; 3× simultaneous global multipath mesh, Zero-RTT XOR FEC, and Multi Internet bonding.</p>
				</div>

				<div class="feature-card">
					<span class="ui-badge">OPEN ENGINE</span>
					<h3>Self-Host Relay</h3>
					<p class="price-val">$0 <span class="muted">/ your VPS</span></p>
					<p class="card-desc">Run `vynx-relay` on Hetzner, OVH, or Vultr with full multipath deduplication and custom endpoints.</p>
				</div>
			</div>
		</section>

		<!-- Download CTA -->
		<section id="download" class="download-banner">
			<div class="download-copy">
				<h2>Ready to lock your route?</h2>
				<p class="muted">
					Download the standalone Windows desktop client (`vynx-desktop.exe`) — 8.5 MB, zero bloat,
					instant setup.
				</p>
			</div>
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
				Download for Windows
			</button>
		</section>
	</main>

	<footer id="support" class="web-footer">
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
		background: #0a0a0a;
		color: #ffffff;
	}

	/* Luduvo-exact Top Navigation Bar */
	.topnav {
		position: sticky;
		top: 0;
		z-index: 30;
		height: 3.75rem;
		background: rgba(17, 17, 17, 0.94);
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
		color: #8a8a8a;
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

	.nav-link[data-active='true'] {
		font-weight: 600;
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
		gap: 0.95rem;
	}

	.stat-item {
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		color: #8a8a8a;
		font-size: 13px;
	}

	.bell-wrap {
		position: relative;
		display: inline-flex;
		color: #8a8a8a;
	}

	.notif-badge {
		position: absolute;
		top: -5px;
		right: -6px;
		min-width: 16px;
		height: 16px;
		padding: 0 4px;
		border-radius: 5px;
		background: #cfe8ff;
		color: #090d12;
		font-size: 10px;
		font-weight: 700;
		display: grid;
		place-items: center;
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

	/* Centered ExitLag-inspired Hero Stage */
	.hero-stage {
		position: relative;
		overflow: hidden;
		padding: 4.5rem 1.5rem 0;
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

	.orbit-arcs {
		position: absolute;
		top: 0;
		left: 0;
		width: 480px;
		height: 620px;
		pointer-events: none;
		z-index: 1;
	}

	.hero-center {
		position: relative;
		z-index: 2;
		max-width: 980px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
	}

	.hero-app-badge {
		width: 64px;
		height: 64px;
		border-radius: 14px;
		background: linear-gradient(180deg, #1b222c 0%, #10141a 100%);
		box-shadow: 0 10px 32px rgba(186, 230, 253, 0.14);
		display: grid;
		place-items: center;
		margin-bottom: 1.5rem;
	}

	.hero-app-icon {
		width: 34px;
		height: 34px;
		object-fit: contain;
	}

	.hero-title {
		font-size: clamp(2.25rem, 4.5vw, 3.25rem);
		font-weight: 700;
		letter-spacing: -0.03em;
		line-height: 1.1;
		color: #ffffff;
		margin-bottom: 0.9rem;
	}

	.hero-subtitle {
		font-size: 14.5px;
		color: #8a8a8a;
		margin-bottom: 1.75rem;
	}

	.hero-subtitle strong {
		color: #ffffff;
		font-weight: 600;
	}

	.hero-download-stack {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.85rem;
		margin-bottom: 3.5rem;
	}

	.hero-win-btn {
		min-width: 240px;
		height: 44px;
		font-size: 14.5px;
		text-decoration: none;
	}

	.platform-pills {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.55rem;
		flex-wrap: wrap;
	}

	.platform-pill {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		height: 34px;
		padding: 0 0.85rem;
		border-radius: 6px;
		background: #141416;
		color: #d4d4d8;
		font-size: 12.5px;
		font-weight: 500;
		text-decoration: none;
		transition:
			background var(--transition-fast),
			color var(--transition-fast);
	}

	.platform-pill:hover {
		background: #1e1e22;
		color: #ffffff;
	}

	/* Peeking Live App Preview Window */
	.app-preview {
		width: 100%;
		border-radius: 14px 14px 0 0;
		background:
			radial-gradient(circle at 50% 0%, rgba(186, 230, 253, 0.1), transparent 55%),
			#111113;
		padding: 1.4rem 1.5rem 1.75rem;
		text-align: left;
		display: flex;
		flex-direction: column;
		gap: 1.1rem;
		box-shadow: 0 -10px 40px rgba(0, 0, 0, 0.5);
	}

	.preview-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.preview-title {
		font-size: 15px;
		font-weight: 600;
		color: #ffffff;
	}

	.preview-grid {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 0.75rem;
	}

	@media (max-width: 880px) {
		.topnav-center {
			display: none;
		}
		.preview-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 540px) {
		.preview-grid {
			grid-template-columns: 1fr;
		}
	}

	.preview-card {
		background: #17171a;
		border-radius: 10px;
		padding: 0.85rem 0.95rem;
		display: flex;
		align-items: center;
		gap: 0.75rem;
		transition: background var(--transition-fast);
	}

	.preview-card:hover {
		background: #1d1d21;
	}

	.preview-thumb {
		width: 34px;
		height: 34px;
		border-radius: 6px;
		object-fit: cover;
		flex-shrink: 0;
	}

	.preview-info {
		flex: 1;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: 0.1rem;
	}

	.preview-info strong {
		font-size: 13px;
		font-weight: 600;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.preview-info span {
		font-size: 11px;
		color: #8a8a8a;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.preview-add {
		background: #151518;
		border-radius: 10px;
		color: #8a8a8a;
		display: grid;
		place-items: center;
		min-height: 62px;
		text-decoration: none;
		transition:
			background var(--transition-fast),
			color var(--transition-fast);
	}

	.preview-add:hover {
		background: #1e1e22;
		color: #ffffff;
	}

	/* Main Sections */
	.web-main {
		max-width: 1180px;
		width: 100%;
		margin: 0 auto;
		padding: 3.5rem 1.5rem 4rem;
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
		align-items: flex-start;
		gap: 0.7rem;
	}

	.pro-card {
		background:
			radial-gradient(circle at 80% 0%, rgba(186, 230, 253, 0.12), transparent 60%),
			linear-gradient(180deg, #16181d 0%, #121317 100%);
	}

	.price-val {
		font-size: 1.65rem;
		font-weight: 700;
		letter-spacing: -0.02em;
	}

	.price-val span {
		font-size: 13px;
		font-weight: 500;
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

	/* Rounded-square toggle */
	.sq-toggle {
		width: 20px;
		height: 20px;
		border-radius: 5px;
		background: transparent;
		border: 2px solid #4c4c54;
		display: inline-grid;
		place-items: center;
		flex-shrink: 0;
		cursor: pointer;
		transition: border-color 0.14s var(--ease-in-out);
	}

	.sq-toggle[data-on='true'] {
		border-color: #e0f2fe;
	}

	.sq-knob {
		width: 9px;
		height: 9px;
		border-radius: 2px;
		background: #e0f2fe;
		transform: scale(0);
		transition: transform 0.14s var(--ease-in-out);
	}

	.sq-toggle[data-on='true'] .sq-knob {
		transform: scale(1);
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
