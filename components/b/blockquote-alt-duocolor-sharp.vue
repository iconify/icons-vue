<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ptdshkbxl"/><path class="eol5eyb-i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:blockquote-alt-duocolor-sharp" /></template>
<style>
.eol5eyb-i {
  d: path("M15 7h6m-6 4h6M3 15h18M3 19h18");
}

.nrj6p8qat {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.ptdshkbxl {
  stroke-opacity: 0.4;
  d: path("M3 9h2v2H3V7a2 2 0 0 1 2-2m4 4h2v2H9V7a2 2 0 0 1 2-2");
}

</style>
