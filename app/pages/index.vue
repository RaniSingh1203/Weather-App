<script setup>

const weather = ref(null)
const forecast = ref([])
const hourlyForecast = ref([])

const apiKey = "84689871da83ca0fc00b11228f8c2032"

const currentTime = ref("")

const updateTime = () => {
  currentTime.value = new Date().toLocaleTimeString([], {
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit",
    hour12: true
  })
}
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
const weatherBackground = computed(() => {
  if (!weather.value) return ""

  const condition = weather.value.weather[0].main
  const now = Date.now() / 1000

  const isNight =
    now < weather.value.sys.sunrise ||
    now > weather.value.sys.sunset

  if (condition === "Rain") {
    return "bg-gradient-to-br from-gray-600 to-blue-800 text-white"
  }

  if (condition === "Clouds") {
    return "bg-gradient-to-br from-gray-300 to-gray-500"
  }

  if (condition === "Clear" && isNight) {
    return "bg-gradient-to-br from-indigo-900 to-black text-white"
  }

  if (condition === "Clear") {
    return "bg-gradient-to-br from-yellow-200/50 to-red-200/60"
  }

  return "bg-gray-200"
})
onMounted(() => {
  getLocationWeather()
   updateTime()
  setInterval(updateTime, 1000)
})

</script>

<template>
  <UContainer class="py-20 bg-gradient-to-br from-blue-100 via-indigo-200 to-gray-600
    dark:from-blue-200 dark:via-indigo-400/50 dark:to-grey-900">
<UCard
  v-if="weather"
  :class="`text-center transition-all duration-500 ${weatherBackground}`"
>

      <h1 class="text-3xl font-bold">
        {{ weather.name }}
      </h1>
      <p class="text-sm opacity-70">
  {{ currentTime }}
</p>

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