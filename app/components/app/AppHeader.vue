<script setup lang="ts">
import DocusAppHeader from 'docus/app/components/app/AppHeader.vue'
</script>

<!-- No wrapper element: UHeader is sticky and must stay a child of the page column. -->
<template>
  <UBanner
    title="These docs are for Haraka v3. Haraka v4 is in alpha: see harakamail.com"
    to="https://harakamail.com"
    icon="i-lucide-info"
    :ui="{ container: 'h-auto min-h-12 py-2', title: 'whitespace-normal' }"
  />
  <DocusAppHeader />
</template>
