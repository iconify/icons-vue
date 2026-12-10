<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="iem1pyb4w"/><path class="v_33wotju"/><path class="me6k632rv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:wind-chill-outline-bold" /></template>
<style>
.iem1pyb4w {
  d: path("M16 2v8m-4 0 8 -8");
}

.me6k632rv {
  d: path("M4 20h10");
}

.s0phu2bbs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

.v_33wotju {
  d: path("M3 14h12a3 3 0 1 1 -3 3");
}

</style>
