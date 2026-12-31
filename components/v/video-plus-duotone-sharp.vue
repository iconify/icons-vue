<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zktdzhfnq"/><path class="ztj6pvo6f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:video-plus-duotone-sharp" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.zktdzhfnq {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 6h12v12H3Z");
}

.ztj6pvo6f {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 6h12v12H3Zm12 4l6-3v10l-6-3m-9-2h6M9 9v6");
}

</style>
