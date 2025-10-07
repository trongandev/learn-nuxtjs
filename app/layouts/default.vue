<script setup lang="ts">
import AppHeader from "~/components/ui/button/AppHeader.vue"
</script>

<template>
    <div>
        <AppHeader />
        <slot />
        <AppFooter />
    </div>
</template>
