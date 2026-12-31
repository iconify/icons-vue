<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m802-vbzl"/><path class="ecrtbzbnv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:projector-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ecrtbzbnv {
  d: path("M9.393 6.053a5.001 5.001 0 1 1 9.213 3.896a5.001 5.001 0 0 1-9.213-3.896m1.842 3.114a3.002 3.002 0 0 0 5.529-2.334a3.001 3.001 0 0 0-5.529 2.334M14.01 7a1 1 0 0 1 0 2H14a1 1 0 0 1 0-2ZM8 14a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0Z");
}

.m802-vbzl {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9.099 7a5.003 5.003 0 0 1 9.822.106A4.01 4.01 0 0 1 22 11v3a5.01 5.01 0 0 1-3.497 4.77l.391.783a1 1 0 1 1-1.788.894L16.382 19H7.618l-.724 1.447a1 1 0 1 1-1.788-.894l.391-.783A5.01 5.01 0 0 1 2 14v-2a5 5 0 0 1 5-5Z");
}

</style>
