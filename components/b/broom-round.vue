<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k_ii9ob9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:broom-round" /></template>
<style>
.k_ii9ob9p {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 20H6a1.236 1.236 0 0 1-1.106-1.789l2.553-5.105A2 2 0 0 1 9.237 12h5.527a2 2 0 0 1 1.789 1.106l2.553 5.105A1.236 1.236 0 0 1 18 20zm-2 0v-3m4 3v-3M12 3v9");
}

</style>
