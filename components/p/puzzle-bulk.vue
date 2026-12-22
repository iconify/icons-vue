<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kp1hjmb3d"/><path class="h5l4p1h4t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:puzzle-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.h5l4p1h4t {
  d: path("M17.237 6H19a3 3 0 0 1 3 3v3a1 1 0 0 1-1.447.894A1.237 1.237 0 0 0 18.764 14a1.232 1.232 0 0 0 1.789 1.106A1 1 0 0 1 22 16v3a3 3 0 0 1-3 3H9a3 3 0 0 1-3-3v-1.763a3.238 3.238 0 0 1 0-6.474V9a3 3 0 0 1 3-3h1.763a3.238 3.238 0 0 1 6.474 0M12 8H9a1 1 0 0 0-1 1v3a1 1 0 0 1-1.447.894A1.237 1.237 0 0 0 4.764 14a1.232 1.232 0 0 0 1.789 1.106A1 1 0 0 1 8 16v3a1 1 0 0 0 1 1h10a1 1 0 0 0 1-1v-1.763a3.238 3.238 0 0 1 0-6.474V9a1 1 0 0 0-1-1h-3a1 1 0 0 1-.894-1.447A1.237 1.237 0 0 0 14 4.764a1.232 1.232 0 0 0-1.106 1.789A1 1 0 0 1 12 8");
}

.kp1hjmb3d {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M17.237 6H19a3 3 0 0 1 3 3v3a1 1 0 0 1-1.447.894A1.237 1.237 0 0 0 18.764 14a1.232 1.232 0 0 0 1.789 1.106A1 1 0 0 1 22 16v3a3 3 0 0 1-3 3H9a3 3 0 0 1-3-3v-1.763a3.238 3.238 0 0 1 0-6.474V9a3 3 0 0 1 3-3h1.763a3.238 3.238 0 0 1 6.474 0");
}

</style>
