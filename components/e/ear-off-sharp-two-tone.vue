<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="jz8zvd8yo"/><path class="eavidxwrl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:ear-off-sharp-two-tone" /></template>
<style>
.eavidxwrl {
  d: path("M13.1352 6.772C12.7946 6.5981 12.4087 6.5 12 6.5C10.6193 6.5 9.5 7.6193 9.5 9L9.5 9.8431M22.2929 1.7071L1.7071 22.2929");
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.jz8zvd8yo {
  stroke-opacity: 0.4;
  d: path("M5 10L5 9C5 5.134 8.134 2 12 2C13.7381 2 15.3283 2.6335 16.5522 3.6822M18.2181 5.7819C18.7177 6.7454 19 7.8397 19 9C19 13.4936 15.4839 12.0806 14 19.5C13.5 22 11.821 22 11 22C10.0842 22 9.2643 21.5897 8.714 20.9429");
}

</style>
