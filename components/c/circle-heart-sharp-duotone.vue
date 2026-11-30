<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="tyv81fb_p"/><path class="xgh9ymbzj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:circle-heart-sharp-duotone" /></template>
<style>
.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.tyv81fb_p {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M23 12C23 17.937 17.937 23 12 23C6.063 23 1 17.937 1 12C1 6.063 6.063 1 12 1C17.937 1 23 6.063 23 12Z");
  stroke: none;
}

.xgh9ymbzj {
  d: path("M12 16.5C9.7188 14.5517 7 12.875 7 10.375C7 8.7872 8.3431 7.5 10 7.5C10.75 7.5 11.4213 7.773 12 8.25C12.5787 7.773 13.25 7.5 14 7.5C15.6569 7.5 17 8.7872 17 10.375C17 12.875 14.2812 14.5517 12 16.5Z");
}

</style>
