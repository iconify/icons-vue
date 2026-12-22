<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="gilwoj1ah"/><path class="ah4-mi5nm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:broom-duocolor" /></template>
<style>
.ah4-mi5nm {
  d: path("M12 20H5a.618.618 0 0 1-.553-.894l3.277-6.553A1 1 0 0 1 8.618 12h6.764a1 1 0 0 1 .894.553l3.277 6.553A.618.618 0 0 1 19 20zm-2 0v-3m4 3v-3");
}

.gilwoj1ah {
  stroke-opacity: 0.4;
  d: path("M12 3v9");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
