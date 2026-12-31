<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="g114a9bpr"/><path class="mc3nyn75v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-search-corner-duotone-round" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.g114a9bpr {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 6c-1.005.002-2.998 1.995-3 3c-.002-1.005-1.995-2.998-3-3c1.005-.002 2.998-1.995 3-3c.002 1.005 1.995 2.998 3 3m2.055 6.418a6.84 6.84 0 0 0-2.588 7.592l.145.944A4 4 0 0 1 11 21H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h4a3.97 3.97 0 0 1 3.055 1.418");
}

.mc3nyn75v {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.612 20.954Q11.312 21 11 21H7a4 4 0 0 1-4-4v-2a4 4 0 0 1 4-4h4c1.217 0 2.308.544 3.042 1.402M9 11V9m-2 6v2m4-2v2M9 3c0 1 2 3 3 3c-1 0-3 2-3 3c0-1-2-3-3-3c1 0 3-2 3-3m11 17a2.828 2.828 0 1 1-4-4a2.828 2.828 0 0 1 4 4m0 0l2 2");
}

</style>
