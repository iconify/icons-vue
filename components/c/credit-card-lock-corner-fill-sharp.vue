<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y_wttz34y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:credit-card-lock-corner-fill-sharp" /></template>
<style>
.y_wttz34y {
  fill: currentColor;
  d: path("M22 5v3H2V5a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1M2 10h19.5a.5.5 0 0 1 0 1H18a4.975 4.975 0 0 0-4.724 3.342a1 1 0 0 1-.277.416a3 3 0 0 0-.999 2.24V19a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Zm20 7v4a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1v-4a1 1 0 0 1 1-1a3 3 0 1 1 6 0a1 1 0 0 1 1 1M7 14a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Zm12 2a1 1 0 0 0-2 0Zm-3 2v2h4v-2Z");
}

</style>
