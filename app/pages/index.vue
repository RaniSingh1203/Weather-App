<script setup>

const weather = ref(null)
const forecast = ref([])
const hourlyForecast = ref([])

const apiKey = "84689871da83ca0fc00b11228f8c2032"

const getLocationWeather = () => {
  navigator.geolocation.getCurrentPosition(async (pos) => {

    const lat = pos.coords.latitude
    const lon = pos.coords.longitude

    const weatherRes = await $fetch(
      `https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&units=metric&appid=${apiKey}`
    )

    weather.value = weatherRes

    const forecastRes = await $fetch(
      `https://api.openweathermap.org/data/2.5/forecast?lat=${lat}&lon=${lon}&units=metric&appid=${apiKey}`
    )

    // 5-day forecast
    forecast.value = forecastRes.list.filter((item, index) => index % 8 === 0)

    // next 24 hours (8 entries = 3hr intervals)
    hourlyForecast.value = forecastRes.list.slice(0,8)

  })
}

onMounted(() => {
  getLocationWeather()
})

</script>

<template>
  <UContainer class="py-20 bg-gradient-to-br from-blue-100 via-indigo-200 to-gray-600
    dark:from-blue-400/50 dark:via-indigo-400 dark:to-grey">

    <UCard v-if="weather" class="text-center">

      <h1 class="text-3xl font-bold">
        {{ weather.name }}
      </h1>

      <img
        :src="`https://openweathermap.org/img/wn/${weather.weather[0].icon}@2x.png`"
      />

      <p class="text-4xl font-bold">
        {{ weather.main.temp }}°C
      </p>

      <p class="text-gray-500">
        {{ weather.weather[0].description }}
      </p>

    </UCard>
    <h2 class="text-xl font-bold mt-10 mb-4 text-center">
  Hourly Forecast
</h2>

<div class="grid grid-cols-1 md:grid-cols-8 gap-4 mt-8">

  <UCard
    v-for="hour in hourlyForecast"
    :key="hour.dt"
    class="text-center"
  >

    <p class="text-sm">
     {{ new Date(hour.dt * 1000).toLocaleTimeString([], {
  hour: '2-digit',
  minute: '2-digit',
  hour12: true
}) }}
    </p>

   <img
  v-if="hour.weather"
  :src="`https://openweathermap.org/img/wn/${hour.weather[0].icon}.png`"
/>

    <p class="font-bold">{{ hour.main.temp }}°C</p>

    <p class="text-sm">💧 {{ hour.main.humidity }}%</p>

    <p class="text-sm">🌧️ {{ Math.round(hour.pop * 100) }}%</p>

  </UCard>

</div>
<div>
<h2 class="text-xl font-bold mt-10 mb-4 text-center">
  Next 5 days Forecast
</h2>
    <div class="grid grid-cols-2 md:grid-cols-5 gap-4 mt-8">
 
      <UCard
      
        v-for="day in forecast"
        :key="day.dt"
        class="text-center"
      >

        <p>
          {{ new Date(day.dt * 1000).toLocaleDateString() }}
        </p>

        <img
          :src="`https://openweathermap.org/img/wn/${day.weather[0].icon}.png`"
        />

        <p class="font-bold">
          {{ day.main.temp }}°C
        </p>

      </UCard>
</div>
    </div>

  </UContainer>
</template>