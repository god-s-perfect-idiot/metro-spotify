<script>
	import { router, currentRoute } from '../lib/router.js';
	import { onMount } from 'svelte';
	import { browser, getPlayerId } from '../lib/browser.js';
	import { accountsStore } from '../store/accounts.js';
	import { musicStore } from '../store/music.js';
	import { addToast } from '../store/toast.js';
	import { cacheManager } from '../lib/cache.js';
	
	// Page components
	import PlaylistTracksPage from './spotify/PlaylistTracksPage.svelte';

	let isExiting = false;
	let isLoading = true;
	let playlistId = null;
	let playlistName = '';
	let tracks = [];
	let spotifyApi = null;

	// Get playlist ID from route
	$: {
		if (browser && $currentRoute) {
			const match = $currentRoute.match(/^\/playlist\/(.+)$/);
			if (match && match[1] !== playlistId) {
				playlistId = match[1];
				if (spotifyApi) {
					loadPlaylistTracks();
				}
			}
		}
	}

	// Initialize Spotify on page load
	onMount(async () => {
		if (browser) {
			accountsStore.loadFromStorage();
			await initializeSpotify();
		}
	});

	async function initializeSpotify() {
		const hasToken = await accountsStore.hasValidToken('spotify');
		
		if (hasToken) {
			const token = await accountsStore.getAccessToken('spotify');
			await initializeSpotifyApi(token);
			await loadAvailableDevices();
			
			// Extract playlist ID from route
			if ($currentRoute) {
				const match = $currentRoute.match(/^\/playlist\/(.+)$/);
				if (match) {
					playlistId = match[1];
					await loadPlaylistTracks();
				} else {
					router.goto('/playlists');
				}
			}
		} else {
			isLoading = false;
			router.goto('/');
		}
	}

	async function initializeSpotifyApi(token) {
		try {
			const { default: SpotifyWebApi } = await import('spotify-web-api-js');
			spotifyApi = new SpotifyWebApi();
			spotifyApi.setAccessToken(token);
			musicStore.setSpotifyApi(spotifyApi);
		} catch (error) {
			console.error('Error initializing Spotify API:', error);
		}
	}

	async function loadAvailableDevices() {
		if (!spotifyApi) return;

		try {
			const devices = await spotifyApi.getMyDevices();
			const availableDevices = devices.devices || [];

			// Get player ID to match the correct device for this tab
			const playerId = getPlayerId();
			const metroPlayer = availableDevices.find(
				(device) => {
					if (playerId) {
						// Match device name that starts with "Metro Spotify" and contains the player ID
						return device.name === `Metro Spotify (${playerId})` || device.name.startsWith('Metro Spotify');
					} else {
						// Fallback to exact match or pattern match if no player ID
						return device.name === 'Metro Spotify' || device.name.startsWith('Metro Spotify');
					}
				}
			);

			if (metroPlayer) {
				musicStore.setSelectedDeviceId(metroPlayer.id);
			} else {
				// DO NOT fall back to other devices - only use Metro Spotify
				musicStore.setSelectedDeviceId(null);
			}
		} catch (error) {
			console.error('Error loading devices:', error);
		}
	}

	async function loadPlaylistTracks() {
		if (!spotifyApi || !playlistId) return;

		isLoading = true;
		try {
			const cacheKey = cacheManager.getPlaylistTracksKey(playlistId);
			
			// First, get playlist info to get the name (not cached as it might change)
			const playlistInfo = await spotifyApi.getPlaylist(playlistId);
			playlistName = playlistInfo.name || 'Playlist';

			// Load tracks with caching
			const cachedData = await cacheManager.getOrFetch(cacheKey, async () => {
				let allTracks = [];
				let offset = 0;
				const limit = 100;
				let hasMore = true;

				while (hasMore) {
					// Spotify's 2026 Dev Mode changes replaced /playlists/{id}/tracks with
					// /playlists/{id}/items; each entry carries its track as `item` (or `track`).
					const raw = await spotifyApi.getGeneric(
						`https://api.spotify.com/v1/playlists/${playlistId}/items?limit=${limit}&offset=${offset}`
					);
					const response = {
						...raw,
						items: (raw.items || []).map((i) => ({ ...i, track: i.item ?? i.track }))
					};
					const fetchedTracks = response.items
						.map((item) => item.track)
						.filter((track) => track && track.uri);

					if (fetchedTracks.length === 0) {
						hasMore = false;
					} else {
						allTracks = allTracks.concat(fetchedTracks);
						offset += limit;

						if (fetchedTracks.length < limit || !response.next) {
							hasMore = false;
						}
					}
				}

				return allTracks.map(track => ({
					...track,
					type: 'spotify'
				}));
			}, { cacheType: 'playlist_tracks' });

			tracks = cachedData;
			// Don't set queue here - queue is set when playing via playTrack()
		} catch (error) {
			console.error('Error loading playlist tracks:', error);
			if (error.status === 401) {
				accountsStore.logout('spotify');
				router.goto('/');
			} else if (error.status === 404) {
				addToast('Playlist not found');
				router.goto('/playlists');
			} else {
				addToast('Failed to load playlist tracks');
			}
		} finally {
			isLoading = false;
		}
	}

	async function handlePlaySong(uri, song) {
		if (!spotifyApi || !song) return;

		try {
			const track = {
				...song,
				type: 'spotify'
			};
			
			// Find the index of the current track in the list
			const songIndex = tracks.findIndex((s) => s.uri === uri);
			
			await musicStore.playTrack(track, songIndex >= 0 ? songIndex : -1, tracks);
			router.goto('/now-playing');
		} catch (error) {
			console.error('Error playing song:', error);
			if (error.message && error.message.includes('Metro Spotify device not found')) {
				addToast('Device not found. Wait and retry');
			} else if (error.status === 404) {
				addToast('No active device found');
			} else if (error.status === 403) {
				addToast('Premium account required');
			} else {
				addToast('Error playing song');
			}
		}
	}

	// Check if user is authenticated
	$: isAuthenticated = accountsStore.isAuthenticatedSync('spotify');
</script>

<div class="page-holder">
	<PlaylistTracksPage
		{isExiting}
		{isLoading}
		{playlistName}
		{tracks}
		onPlaySong={handlePlaySong}
	/>
</div>

