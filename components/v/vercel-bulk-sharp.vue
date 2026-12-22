<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y4sdyunvp"/><path class="fembm_ure"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:vercel-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.fembm_ure {
  d: path("M21.872 18.51A1 1 0 0 1 21 20H3a1 1 0 0 1-.872-1.49l9-16a1.002 1.002 0 0 1 1.744 0ZM12 5.04L4.71 18h14.58Z");
}

.y4sdyunvp {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.872 2.51l9 16A1 1 0 0 1 21 20H3a1 1 0 0 1-.872-1.49l9-16a1.002 1.002 0 0 1 1.744 0");
}

</style>
