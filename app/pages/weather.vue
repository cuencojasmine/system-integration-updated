<template>
  <!-- Added 'fluid' and 'pa-0' to make it span the entire viewport -->
  <v-container fluid class="weather-page pa-0 fill-height d-flex flex-column align-center justify-center">
    <div class="page-header text-center mb-6">
      <div class="eyebrow">
        <v-icon icon="mdi-cloud-outline" size="14" class="mr-1" />
        Live conditions
      </div>
      <h1 class="page-title">Weather</h1>
      <p class="page-subtitle">Search anywhere, see it right now</p>
    </div>

    <Transition name="card-pop" appear>
      <WeatherCard />
    </Transition>
  </v-container>
</template>

<script setup>
</script>

<style scoped>
.weather-page {
  position: relative;
  min-height: 100vh;
  width: 100vw; /* Forces the background to cover the full width */
  margin: 0;
  background:
    radial-gradient(circle at 18% 18%, rgba(79, 168, 255, 0.18), transparent 45%),
    radial-gradient(circle at 85% 75%, rgba(255, 157, 92, 0.14), transparent 50%),
    #0F1320;
}

.page-header { font-family: 'Inter', sans-serif; }

.eyebrow {
  display: inline-flex;
  align-items: center;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.55);
  margin-bottom: 6px;
}

.page-title {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 700;
  font-size: 2.1rem;
  color: #fff;
  letter-spacing: -0.5px;
  margin: 0;
}

.page-subtitle {
  font-size: 0.92rem;
  color: rgba(255, 255, 255, 0.6);
  margin: 4px 0 0;
}

.card-pop-enter-active { transition: opacity 0.5s ease, transform 0.5s ease; }
.card-pop-enter-from { opacity: 0; transform: translateY(16px) scale(0.97); }

@media (prefers-reduced-motion: reduce) {
  .card-pop-enter-active { transition: none; }
}
</style>