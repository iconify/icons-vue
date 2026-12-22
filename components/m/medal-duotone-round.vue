<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ahwq-ibll"/><path class="psu_6ub9h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:medal-duotone-round" /></template>
<style>
.ahwq-ibll {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M6.316 3.949A.72.72 0 0 1 7 3h2.382c.379 0 .725.214.894.553L12 7l1.724-3.447A1 1 0 0 1 14.618 3H17a.72.72 0 0 1 .684.949L15 12a4.999 4.999 0 1 1-7.743 5.581A5 5 0 0 1 9 12ZM9 12h6a5 5 0 0 0-6 0");
}

.ft5dv1b6b {
  fill: none;
}

.psu_6ub9h {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 16a5 5 0 1 0 10 0a5 5 0 0 0-10 0m2-4L6.316 3.949A.72.72 0 0 1 7 3h2.382a1 1 0 0 1 .894.553L12 7l1.724-3.447A1 1 0 0 1 14.618 3H17a.72.72 0 0 1 .684.949L15 12");
}

</style>
