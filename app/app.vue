<script setup>
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
 
  htmlAttrs: {
    lang: 'en'
  }
})

const title = 'Weather'
const description = 'A weather app with next 5 days forcast.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  
})
</script>

<template>
  <UApp>
    <UHeader class=" bg-gradient-to-r from-indigo-950 via-grey-200 to-blue-200
    dark:from-blue-900 dark:via-gray-700 dark:to-black">
      <template #left>
        <h1 class="font-bold text-2xl text-white">Weather-App</h1>

     
      </template>

      <template #right>
        <UColorModeButton />

        <UButton
          to="https://github.com/nuxt-ui-templates/starter"
          target="_blank"
          icon="i-simple-icons-github"
          aria-label="GitHub"
          color="neutral"
          variant="ghost"
        />
      </template>
    </UHeader>

    <UMain>
      <NuxtPage />
    </UMain>

  </UApp>
</template>
