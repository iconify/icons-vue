<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="q6gf6-m1f"/><path class="wbdqlhkty"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:list-pen-two-tone" /></template>
<style>
.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.q6gf6-m1f {
  stroke-opacity: 0.4;
  d: path("M2 4L22 4M2 11L14.2218 11M2 18L9.4919 18");
}

.wbdqlhkty {
  d: path("M21.5607 13.5607L16.5355 18.5858L13 20L14.4142 16.4645L19.4393 11.4393C19.7207 11.158 20.1022 11 20.5 11C20.8978 11 21.2794 11.158 21.5607 11.4393C21.842 11.7206 22 12.1022 22 12.5C22 12.8978 21.842 13.2793 21.5607 13.5607Z");
}

</style>
