<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vh-c84nhm"/><path class="u6o4s1b6h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:map-pin-check-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.u6o4s1b6h {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9.716 20.806C6.754 18.749 3 14.844 3 10a7 7 0 1 1 14 0c0 .919-.135 1.804-.374 2.649M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9m7 9l2 2l4-4");
}

.vh-c84nhm {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m15.662 12.382l-2.073 1.869a4 4 0 0 0-2.495 2.863l-.012.05l-.795 2.819l-.572.823C6.753 18.749 3 14.843 3 10a6.999 6.999 0 1 1 14 0a9.7 9.7 0 0 1-.374 2.649l-.945-.267Z");
}

</style>
