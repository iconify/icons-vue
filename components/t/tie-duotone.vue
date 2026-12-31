<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="tmd3g9z5c"/><path class="mblzpwega"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tie-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.mblzpwega {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m14 7l2.805 8.414a1 1 0 0 1-.242 1.023l-3.856 3.856a1 1 0 0 1-1.414 0l-3.856-3.856a1 1 0 0 1-.242-1.023L10 7m0 0L8.447 3.894A.618.618 0 0 1 9 3h6c.46 0 .758.483.553.894L14 7Z");
}

.tmd3g9z5c {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m14 7l2.805 8.414c.119.359.026.755-.242 1.023l-3.856 3.856a1 1 0 0 1-1.414 0l-3.856-3.856a1 1 0 0 1-.242-1.023L10 7L8.447 3.894A.62.62 0 0 1 9 3h6a.62.62 0 0 1 .553.894Z");
}

</style>
