<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u5zu0hbft"/><path class="j-rfgxbdg"/><path class="a5wemabtu"/><path class="g18ctfakn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconmind:nappy-duotone-thin" /></template>
<style>
.a5wemabtu {
  d: path("M5 11.5v-3h4v3");
}

.g18ctfakn {
  d: path("M15 11.5v-3h4v3");
}

.hntgybcog {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

.j-rfgxbdg {
  d: path("M5 11.5h14l-7 7Z");
}

.u5zu0hbft {
  fill: currentColor;
  d: path("M5 11.5h14l-7 7Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
