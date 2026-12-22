<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="yrf4zkb1c"/><path class="flufyc5hw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:receipt-plus-duotone-round" /></template>
<style>
.flufyc5hw {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3h4a4 4 0 0 1 4 4v13c0 .46-.483.758-.894.553l-2.659-1.33a1 1 0 0 0-.894 0l-3.106 1.553a1 1 0 0 1-.894 0l-3.106-1.552a1 1 0 0 0-.894 0l-2.659 1.329A.618.618 0 0 1 4 20V7a4 4 0 0 1 4-4zm-3 8h6m-3-3v6");
}

.ft5dv1b6b {
  fill: none;
}

.yrf4zkb1c {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M16 3a4 4 0 0 1 4 4v13a.62.62 0 0 1-.894.553l-2.659-1.329a1 1 0 0 0-.894 0l-3.106 1.552a1 1 0 0 1-.894 0l-3.106-1.552a1 1 0 0 0-.894 0l-2.659 1.329A.62.62 0 0 1 4 20V7a4 4 0 0 1 4-4Z");
}

</style>
