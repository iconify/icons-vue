<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-6971gaz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rotate-device-round" /></template>
<style>
.q-6971gaz {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14 14l-2.4 2.4a2.263 2.263 0 0 1-3.2 0l-.8-.8a2.263 2.263 0 0 1 0-3.2l4.8-4.8a2.263 2.263 0 0 1 3.2 0l.8.8a2.263 2.263 0 0 1 0 3.2zM3 11a9.01 9.01 0 0 1 4-7M3 4h4v4m14 5a9.01 9.01 0 0 1-4 7m4 0h-4v-4");
}

</style>
