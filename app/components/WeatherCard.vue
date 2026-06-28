<template>
  <v-card
    class="weather-card mx-auto"
    max-width="420"
    rounded="xl"
    elevation="0"
    :style="cardStyle"
  >
    <!-- Animated backdrop: sun rays / clouds / rain / snow / stars / lightning -->
    <div class="scene-layer" aria-hidden="true">
      <svg viewBox="0 0 400 190" preserveAspectRatio="xMidYMid slice">
        <!-- Stars (night, clear or partly cloudy) -->
        <g v-if="!isDay && (theme.key === 'clear' || theme.key === 'clouds')">
          <circle
            v-for="(s, i) in stars"
            :key="'star' + i"
            :cx="s.x" :cy="s.y" :r="s.size"
            class="star"
            :style="{ animationDelay: s.delay + 's' }"
          />
        </g>

        <!-- Sun -->
        <g v-if="isDay && theme.key === 'clear'" class="sun-group">
          <circle cx="320" cy="68" r="26" class="sun-core" />
          <g class="sun-rays">
            <line v-for="n in 8" :key="'ray' + n" x1="320" y1="68" x2="320" y2="26"
              :transform="`rotate(${n * 45} 320 68)`" class="sun-ray" />
          </g>
        </g>

        <!-- Moon -->
        <g v-if="!isDay && theme.key === 'clear'" class="moon-group">
          <circle cx="320" cy="68" r="22" class="moon-core" />
          <circle cx="312" cy="60" r="3.5" class="moon-crater" />
          <circle cx="328" cy="72" r="2.2" class="moon-crater" />
        </g>

        <!-- Drifting clouds (clear/partly, overcast, drizzle, rain, snow, thunder) -->
        <g v-if="theme.key !== 'fog'">
          <g
            v-for="(c, i) in cloudsForTheme"
            :key="'cloud' + i"
            class="cloud"
            :style="{ animationDuration: c.duration + 's', animationDelay: c.delay + 's', opacity: c.opacity }"
          >
            <ellipse :cx="c.x" :cy="c.y" :rx="c.scale * 34" :ry="c.scale * 16" />
            <ellipse :cx="c.x + c.scale * 24" :cy="c.y - c.scale * 6" :rx="c.scale * 26" :ry="c.scale * 14" />
            <ellipse :cx="c.x - c.scale * 22" :cy="c.y + c.scale * 2" :rx="c.scale * 22" :ry="c.scale * 12" />
          </g>
        </g>

        <!-- Fog bands -->
        <g v-if="theme.key === 'fog'">
          <rect v-for="(f, i) in fogBands" :key="'fog' + i"
            x="-60" :y="f.y" width="520" :height="f.h"
            class="fog-band" :style="{ animationDuration: f.duration + 's', animationDelay: f.delay + 's' }" />
        </g>

        <!-- Rain -->
        <g v-if="['rain', 'drizzle'].includes(theme.key)">
          <line v-for="(r, i) in rainDrops" :key="'rain' + i"
            :x1="r.x" y1="-10" :x2="r.x - 6" y2="16"
            class="rain-drop" :style="{ animationDuration: r.duration + 's', animationDelay: r.delay + 's' }" />
        </g>

        <!-- Snow -->
        <g v-if="theme.key === 'snow'">
          <circle v-for="(s, i) in snowFlakes" :key="'snow' + i"
            :cx="s.x" cy="-10" :r="s.size"
            class="snow-flake" :style="{ animationDuration: s.duration + 's', animationDelay: s.delay + 's' }" />
        </g>

        <!-- Lightning -->
        <g v-if="theme.key === 'thunder'">
          <polygon points="120,10 100,70 118,70 96,130 150,58 128,58 146,10"
            class="lightning-bolt" />
        </g>
      </svg>
    </div>

    <!-- Header: location + search toggle -->
    <div class="card-header">
      <div class="location-pill">
        <v-icon icon="mdi-map-marker" size="15" />
        <span class="location-text">{{ currentCityName || 'Locating...' }}</span>
      </div>
      <v-btn
        icon
        variant="text"
        size="small"
        class="header-btn"
        @click="searchOpen = !searchOpen"
        :aria-label="searchOpen ? 'Close search' : 'Search for a city'"
      >
        <v-icon :icon="searchOpen ? 'mdi-close' : 'mdi-magnify'" size="20" />
      </v-btn>
    </div>

    <v-expand-transition>
      <div v-if="searchOpen" class="search-wrap">
        <v-text-field
          v-model="citySearch"
          label="Search for a city..."
          variant="solo-filled"
          density="compact"
          flat
          rounded="lg"
          hide-details="auto"
          autofocus
          class="search-field"
          :loading="isSearching"
          @keyup.enter="searchCity"
        >
          <template v-slot:append-inner>
            <v-btn
              icon="mdi-arrow-right"
              variant="text"
              size="small"
              @click="searchCity"
              :disabled="!citySearch.trim()"
            ></v-btn>
          </template>
        </v-text-field>
      </div>
    </v-expand-transition>

    <!-- Error state -->
    <div v-if="errorMessage" class="error-state">
      <v-icon icon="mdi-alert-circle-outline" size="28" class="mb-2" />
      <div>{{ errorMessage }}</div>
    </div>

    <template v-else>
      <!-- Hero: icon + big temperature -->
      <div class="hero">
        <v-icon class="hero-icon" :icon="displayIcon" size="84" />
        <div class="hero-temp-row">
          <span class="hero-temp">{{ temperature }}</span>
          <span class="hero-deg">°C</span>
        </div>
        <div class="hero-condition">{{ conditionData.label }}</div>
        <div v-if="dailyHigh !== null" class="hero-range">
          <v-icon size="13" icon="mdi-arrow-up-thin" />{{ dailyHigh }}°
          <v-icon size="13" icon="mdi-arrow-down-thin" class="ml-3" />{{ dailyLow }}°
        </div>
      </div>

      <!-- Stat chips: feels like / humidity / wind / UV -->
      <div class="stats-row">
        <div v-for="stat in statChips" :key="stat.label" class="stat-chip">
          <v-icon :icon="stat.icon" size="17" class="stat-icon" />
          <span class="stat-value">{{ stat.value }}</span>
          <span class="stat-label">{{ stat.label }}</span>
        </div>
      </div>

      <!-- Hourly forecast strip -->
      <div v-if="hourlyForecast.length" class="hourly-row">
        <div v-for="h in hourlyForecast" :key="h.time" class="hour-chip">
          <span class="hour-label">{{ h.label }}</span>
          <v-icon :icon="h.icon" size="20" />
          <span class="hour-temp">{{ h.temp }}°</span>
        </div>
      </div>
    </template>

    <v-card-actions class="justify-center refresh-row">
      <v-btn
        variant="tonal"
        size="small"
        rounded="pill"
        prepend-icon="mdi-refresh"
        class="refresh-btn"
        @click="fetchWeather"
        :loading="isWeatherLoading"
        :disabled="!!errorMessage"
      >
        Refresh
      </v-btn>
    </v-card-actions>
  </v-card>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import weatherIcons from '~/assets/weather-icons.json'

// ---------- Props (sensible defaults match the original hardcoded location) ----------
const props = defineProps({
  initialCity: { type: String, default: 'San Fernando, Philippines' },
  initialLat: { type: Number, default: 15.0286 },
  initialLon: { type: Number, default: 120.6920 },
})

// ---------- Visual theme tokens, per weather condition + time of day ----------
// 4-6 named colors per mood, used to drive the gradient backdrop, accent and text colour.
const THEME_STYLES = {
  clear: {
    day:   { gradient: 'linear-gradient(160deg, #FFD27A 0%, #FF9D5C 38%, #4FA8FF 100%)', accent: '#FFFFFF', text: '#3A2400', chip: 'rgba(255,255,255,0.38)' },
    night: { gradient: 'linear-gradient(160deg, #0B1437 0%, #1E2A5E 45%, #2D3A78 100%)', accent: '#C7D2FE', text: '#EAEDFF', chip: 'rgba(255,255,255,0.10)' },
  },
  clouds: {
    day:   { gradient: 'linear-gradient(160deg, #9FB2CE 0%, #6B7C97 60%, #475569 100%)', accent: '#F1F5F9', text: '#10182B', chip: 'rgba(255,255,255,0.30)' },
    night: { gradient: 'linear-gradient(160deg, #1E293B 0%, #334155 60%, #475569 100%)', accent: '#94A3B8', text: '#F1F5F9', chip: 'rgba(255,255,255,0.10)' },
  },
  fog: {
    day:   { gradient: 'linear-gradient(160deg, #DCE2EC 0%, #B7C0CE 60%, #9CA3AF 100%)', accent: '#F8FAFC', text: '#1F2937', chip: 'rgba(255,255,255,0.45)' },
    night: { gradient: 'linear-gradient(160deg, #3B3F4C 0%, #545A68 60%, #6B7280 100%)', accent: '#D1D5DB', text: '#F3F4F6', chip: 'rgba(255,255,255,0.12)' },
  },
  drizzle: {
    day:   { gradient: 'linear-gradient(160deg, #6FB8C9 0%, #2D8FA6 60%, #1B5E70 100%)', accent: '#E0FBFF', text: '#062126', chip: 'rgba(255,255,255,0.28)' },
    night: { gradient: 'linear-gradient(160deg, #0F2F38 0%, #163E48 60%, #1B4E58 100%)', accent: '#5FC9D6', text: '#E6FBFD', chip: 'rgba(255,255,255,0.10)' },
  },
  rain: {
    day:   { gradient: 'linear-gradient(160deg, #3E7C92 0%, #235870 60%, #0F4C5C 100%)', accent: '#2DD4BF', text: '#EAFBF9', chip: 'rgba(255,255,255,0.20)' },
    night: { gradient: 'linear-gradient(160deg, #0A222B 0%, #0F343F 60%, #123E4A 100%)', accent: '#2DD4BF', text: '#DFF7F4', chip: 'rgba(255,255,255,0.10)' },
  },
  snow: {
    day:   { gradient: 'linear-gradient(160deg, #EAF1F8 0%, #C9DAE9 60%, #9FB6CC 100%)', accent: '#FFFFFF', text: '#1E293B', chip: 'rgba(255,255,255,0.50)' },
    night: { gradient: 'linear-gradient(160deg, #283448 0%, #3B4A63 60%, #51627F 100%)', accent: '#E2E8F0', text: '#F8FAFC', chip: 'rgba(255,255,255,0.12)' },
  },
  thunder: {
    day:   { gradient: 'linear-gradient(160deg, #4B3B6B 0%, #2D1B4E 60%, #1A0F33 100%)', accent: '#FDE047', text: '#F5F0FF', chip: 'rgba(255,255,255,0.14)' },
    night: { gradient: 'linear-gradient(160deg, #1A0F33 0%, #150B29 60%, #0D061B 100%)', accent: '#FDE047', text: '#F5F0FF', chip: 'rgba(255,255,255,0.10)' },
  },
}

// ---------- State ----------
const citySearch = ref('')
const searchOpen = ref(false)
const currentCityName = ref(props.initialCity)
const currentLat = ref(props.initialLat)
const currentLon = ref(props.initialLon)

const weatherData = ref(null)
const isSearching = ref(false)
const isWeatherLoading = ref(false)
const errorMessage = ref('')

// ---------- Static decorative scene data (generated once, not reactive) ----------
function rand(min, max) { return Math.random() * (max - min) + min }

const stars = Array.from({ length: 16 }, () => ({
  x: rand(20, 380), y: rand(8, 90), size: rand(0.8, 2.2), delay: rand(0, 4),
}))

const fogBands = [
  { y: 20, h: 18, duration: 14, delay: 0 },
  { y: 50, h: 22, duration: 18, delay: 2 },
  { y: 85, h: 16, duration: 16, delay: 4 },
]

const rainDrops = Array.from({ length: 16 }, () => ({
  x: rand(0, 400), duration: rand(0.5, 0.9), delay: rand(0, 1.2),
}))

const snowFlakes = Array.from({ length: 18 }, () => ({
  x: rand(0, 400), size: rand(1.5, 3), duration: rand(4, 7), delay: rand(0, 4),
}))

// Cloud sets: lighter for clear skies, denser/darker for overcast & storms
const cloudsForTheme = computed(() => {
  const dense = ['clouds', 'rain', 'drizzle', 'snow', 'thunder'].includes(theme.value.key)
  const count = dense ? 4 : 2
  const base = [
    { x: 70, y: 40, scale: 1.1, duration: 38, delay: 0, opacity: 0.9 },
    { x: 240, y: 70, scale: 0.85, duration: 46, delay: 4, opacity: 0.75 },
    { x: 340, y: 110, scale: 0.7, duration: 32, delay: 2, opacity: 0.6 },
    { x: 150, y: 120, scale: 0.95, duration: 42, delay: 6, opacity: 0.7 },
  ]
  return base.slice(0, count)
})

// ---------- Lookups: condition data, theme, day/night ----------
const weatherCode = computed(() => weatherData.value?.current?.weather_code)
const isDay = computed(() => weatherData.value?.current?.is_day !== 0)

const conditionData = computed(() => {
  const code = weatherCode.value
  return weatherIcons[code] ?? weatherIcons['Default']
})

const displayIcon = computed(() => (isDay.value ? conditionData.value.icon : conditionData.value.iconNight))

const theme = computed(() => {
  const key = conditionData.value.theme || 'clouds'
  const variant = isDay.value ? 'day' : 'night'
  return { key, ...THEME_STYLES[key][variant] }
})

const cardStyle = computed(() => ({
  background: theme.value.gradient,
  color: theme.value.text,
  '--w-text': theme.value.text,
  '--w-accent': theme.value.accent,
  '--w-chip': theme.value.chip,
}))

// ---------- Readings ----------
const temperature = computed(() => Math.round(weatherData.value?.current?.temperature_2m ?? 0))

const dailyHigh = computed(() => {
  const v = weatherData.value?.daily?.temperature_2m_max?.[0]
  return v === undefined ? null : Math.round(v)
})
const dailyLow = computed(() => {
  const v = weatherData.value?.daily?.temperature_2m_min?.[0]
  return v === undefined ? null : Math.round(v)
})

// Index into the hourly arrays that corresponds to "right now"
const currentHourIndex = computed(() => {
  const times = weatherData.value?.hourly?.time
  const now = weatherData.value?.current?.time
  if (!times || !now) return 0
  const idx = times.findIndex((t) => t >= now)
  return idx === -1 ? 0 : idx
})

const statChips = computed(() => {
  if (!weatherData.value) return []
  const apparent = weatherData.value.current?.apparent_temperature
  const humidity = weatherData.value.current?.relative_humidity_2m
  const wind = weatherData.value.current?.wind_speed_10m
  const uv = weatherData.value.hourly?.uv_index?.[currentHourIndex.value]

  return [
    { label: 'Feels like', icon: 'mdi-thermometer', value: apparent !== undefined ? `${Math.round(apparent)}°` : '--' },
    { label: 'Humidity', icon: 'mdi-water-percent', value: humidity !== undefined ? `${Math.round(humidity)}%` : '--' },
    { label: 'Wind', icon: 'mdi-weather-windy', value: wind !== undefined ? `${Math.round(wind)} km/h` : '--' },
    { label: 'UV index', icon: 'mdi-weather-sunny-alert', value: uv !== undefined ? `${Math.round(uv)}` : '--' },
  ]
})

function formatHourLabel(isoString, idx) {
  if (idx === 0) return 'Now'
  const hour = parseInt(isoString.substring(11, 13), 10)
  const h12 = hour % 12 === 0 ? 12 : hour % 12
  return `${h12}${hour < 12 ? 'AM' : 'PM'}`
}

const hourlyForecast = computed(() => {
  const hourly = weatherData.value?.hourly
  if (!hourly?.time) return []
  const start = currentHourIndex.value
  return hourly.time.slice(start, start + 8).map((time, i) => {
    const code = hourly.weather_code[start + i]
    const hour = parseInt(time.substring(11, 13), 10)
    const nightHour = hour < 6 || hour >= 18
    const data = weatherIcons[code] ?? weatherIcons['Default']
    return {
      time,
      label: formatHourLabel(time, i),
      icon: nightHour ? data.iconNight : data.icon,
      temp: Math.round(hourly.temperature_2m[start + i]),
    }
  })
})

// ---------- API calls ----------
const fetchWeather = async () => {
  isWeatherLoading.value = true
  errorMessage.value = ''

  try {
    weatherData.value = await $fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${currentLat.value}&longitude=${currentLon.value}` +
      `&current=temperature_2m,apparent_temperature,relative_humidity_2m,weather_code,wind_speed_10m,is_day` +
      `&hourly=temperature_2m,weather_code,uv_index` +
      `&daily=temperature_2m_max,temperature_2m_min` +
      `&timezone=auto&forecast_days=2`
    )
  } catch (error) {
    errorMessage.value = 'Unable to fetch current weather.'
  } finally {
    isWeatherLoading.value = false
  }
}

const searchCity = async () => {
  if (!citySearch.value.trim()) return

  isSearching.value = true
  errorMessage.value = ''

  try {
    const geoResponse = await $fetch(
      `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(citySearch.value)}&count=1&language=en&format=json`
    )

    if (geoResponse.results && geoResponse.results.length > 0) {
      const location = geoResponse.results[0]

      currentLat.value = location.latitude
      currentLon.value = location.longitude
      currentCityName.value = `${location.name}, ${location.country || ''}`

      citySearch.value = ''
      searchOpen.value = false
      await fetchWeather()
    } else {
      errorMessage.value = `Could not find "${citySearch.value}". Try a different city.`
    }
  } catch (error) {
    errorMessage.value = 'Failed to connect to search service.'
  } finally {
    isSearching.value = false
  }
}

onMounted(() => {
  fetchWeather()
})
</script>

<style>
/* Fonts: a confident grotesque for display + readout numbers set in a mono face
   (a little "weather station instrument" personality), Inter for everything else. */
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@500;600;700&display=swap');
</style>

<style scoped>
.weather-card {
  position: relative;
  overflow: hidden;
  font-family: 'Inter', sans-serif;
  transition: background 0.6s ease;
}

/* ---------- Scene backdrop ---------- */
.scene-layer {
  position: absolute;
  inset: 0;
  height: 190px;
  overflow: hidden;
  pointer-events: none;
  -webkit-mask-image: linear-gradient(to bottom, rgba(0, 0, 0, 0.1) 0%, rgba(0, 0, 0, 0.1) 16%, black 46%);
  mask-image: linear-gradient(to bottom, rgba(0, 0, 0, 0.1) 0%, rgba(0, 0, 0, 0.1) 16%, black 46%);
}
.scene-layer svg {
  width: 100%;
  height: 100%;
  display: block;
}

.star { fill: #ffffff; animation: twinkle 3s ease-in-out infinite; }
@keyframes twinkle { 0%, 100% { opacity: 0.15; } 50% { opacity: 0.9; } }

.sun-core { fill: #FFF3D6; filter: drop-shadow(0 0 18px rgba(255, 211, 120, 0.9)); }
.sun-rays { animation: rotate-rays 50s linear infinite; transform-origin: 320px 68px; }
.sun-ray { stroke: #FFE9B8; stroke-width: 3; stroke-linecap: round; opacity: 0.8; }
@keyframes rotate-rays { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

.moon-core { fill: #E8ECFF; filter: drop-shadow(0 0 14px rgba(199, 210, 254, 0.6)); }
.moon-crater { fill: rgba(150, 160, 210, 0.5); }

.cloud {
  fill: rgba(255, 255, 255, 0.85);
  animation: drift-cloud linear infinite alternate;
}
@keyframes drift-cloud {
  from { transform: translateX(-18px); }
  to { transform: translateX(18px); }
}

.fog-band {
  fill: rgba(255, 255, 255, 0.35);
  filter: blur(6px);
  animation: drift-fog ease-in-out infinite alternate;
}
@keyframes drift-fog {
  from { transform: translateX(-30px); opacity: 0.5; }
  to { transform: translateX(30px); opacity: 0.85; }
}

.rain-drop {
  stroke: rgba(224, 247, 255, 0.75);
  stroke-width: 2.5;
  stroke-linecap: round;
  animation: fall-rain linear infinite;
}
@keyframes fall-rain {
  from { transform: translateY(0); opacity: 0; }
  10% { opacity: 1; }
  to { transform: translateY(210px); opacity: 0.2; }
}

.snow-flake {
  fill: rgba(255, 255, 255, 0.9);
  animation: fall-snow linear infinite;
}
@keyframes fall-snow {
  from { transform: translate(0, 0); opacity: 0; }
  10% { opacity: 1; }
  to { transform: translate(14px, 210px); opacity: 0.3; }
}

.lightning-bolt {
  fill: #FDE047;
  filter: drop-shadow(0 0 10px rgba(253, 224, 71, 0.8));
  animation: flicker 5s ease-in-out infinite;
}
@keyframes flicker {
  0%, 40%, 46%, 100% { opacity: 0; }
  42%, 44% { opacity: 1; }
}

@media (prefers-reduced-motion: reduce) {
  .star, .sun-rays, .cloud, .fog-band, .rain-drop, .snow-flake, .lightning-bolt {
    animation: none !important;
  }
}

/* ---------- Header ---------- */
.card-header {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 14px 0 16px;
}
.location-pill {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--w-text);
  background: var(--w-chip);
  backdrop-filter: blur(8px);
  padding: 5px 12px 5px 9px;
  border-radius: 999px;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.12);
}
.location-text {
  max-width: 200px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.header-btn {
  color: var(--w-text) !important;
  background: var(--w-chip) !important;
  backdrop-filter: blur(8px);
}

.search-wrap {
  position: relative;
  z-index: 1;
  padding: 8px 16px 0;
  color: #1f2937;
}
.search-field :deep(.v-field) {
  background: rgba(255, 255, 255, 0.95);
  color: #1f2937;
}
.search-field :deep(.v-field__input),
.search-field :deep(input) {
  color: #1f2937 !important;
  caret-color: #1f2937;
}
.search-field :deep(.v-label) {
  color: rgba(31, 41, 55, 0.6) !important;
}
.search-field :deep(.v-icon) {
  color: #1f2937 !important;
  opacity: 0.85;
}
.search-field :deep(.v-btn--disabled .v-icon) {
  opacity: 0.35;
}

/* ---------- Error ---------- */
.error-state {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 40px 20px;
  font-weight: 500;
  color: var(--w-text);
}

/* ---------- Hero ---------- */
.hero {
  position: relative;
  z-index: 1;
  text-align: center;
  padding: 6px 16px 4px;
}
.hero-icon {
  color: var(--w-accent);
  filter: drop-shadow(0 4px 14px rgba(0, 0, 0, 0.15));
}
.hero-temp-row {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  gap: 2px;
  line-height: 1;
  margin-top: -4px;
}
.hero-temp {
  font-family: 'JetBrains Mono', monospace;
  font-size: 4.4rem;
  font-weight: 700;
  color: var(--w-text);
  letter-spacing: -2px;
}
.hero-deg {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1.4rem;
  font-weight: 600;
  color: var(--w-text);
  opacity: 0.75;
  margin-top: 6px;
}
.hero-condition {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--w-text);
  margin-top: 2px;
}
.hero-range {
  margin-top: 4px;
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--w-text);
  opacity: 0.8;
  display: inline-flex;
  align-items: center;
}

/* ---------- Stat chips ---------- */
.stats-row {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
  padding: 16px 14px 4px;
}
.stat-chip {
  background: var(--w-chip);
  backdrop-filter: blur(6px);
  border-radius: 14px;
  padding: 10px 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  color: var(--w-text);
}
.stat-icon { color: var(--w-accent); margin-bottom: 2px; }
.stat-value {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.8rem;
  font-weight: 600;
}
.stat-label {
  font-size: 0.62rem;
  font-weight: 500;
  opacity: 0.75;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

/* ---------- Hourly forecast ---------- */
.hourly-row {
  position: relative;
  z-index: 1;
  display: flex;
  gap: 10px;
  padding: 14px 14px 6px;
  overflow-x: auto;
  scrollbar-width: none;
}
.hourly-row::-webkit-scrollbar { display: none; }
.hour-chip {
  flex: 0 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  min-width: 48px;
  color: var(--w-text);
}
.hour-label { font-size: 0.7rem; font-weight: 600; opacity: 0.8; }
.hour-temp {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  font-weight: 600;
}

/* ---------- Refresh ---------- */
.refresh-row {
  position: relative;
  z-index: 1;
  padding-bottom: 14px;
}
.refresh-btn {
  background: var(--w-chip);
  color: var(--w-text) !important;
  font-weight: 600;
  letter-spacing: 0.02em;
}
</style>