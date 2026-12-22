<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h84x0o4se"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-warning-corner-round" /></template>
<style>
.h84x0o4se {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13.4 20.2c-.668.502-1.499.8-2.4.8H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h4c1.38 0 2.596.698 3.315 1.761M9 11V9m-2 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m9 12v3m0 3h.01");
}

</style>
