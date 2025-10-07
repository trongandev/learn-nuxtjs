<script setup lang="ts">
import Button from "./Button.vue"
</script>

<template>
    <header class="flex items-center justify-between px-5 py-3 w-7xl rounded-full fixed bg-sky-700/80 text-white backdrop-blur-xs top-2 left-1/2 -translate-x-1/2 shadow-md z-10">
        <NuxtLink to="/" class="text-xl font-semibold">Nuxt 3 Demo</NuxtLink>
        <nav>
            <ul class="flex gap-3">
                <li><NuxtLink to="/about" class="hover:text-blue-500">About</NuxtLink></li>
                <li><NuxtLink to="/posts/1" class="hover:text-blue-500">Post 1</NuxtLink></li>
                <li><NuxtLink to="/posts/2" class="hover:text-blue-500">Post 2</NuxtLink></li>
            </ul>
        </nav>
        <NuxtLink to="/posts/create">
            <Button variant="secondary">Create Post</Button>
        </NuxtLink>
    </header>
</template>
