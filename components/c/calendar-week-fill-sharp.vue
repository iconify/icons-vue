<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="btv0yltdn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-week-fill-sharp" /></template>
<style>
.btv0yltdn {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h3a1 1 0 0 1 1 1v3H3V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 2 0ZM3 21V10h18v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1m5-6a1 1 0 0 0 0 2h8a1 1 0 0 0 0-2Z");
}

</style>
