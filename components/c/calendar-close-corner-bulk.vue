<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="q84w0bc6s"/><path class="n-jrkrbet"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-close-corner-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.n-jrkrbet {
  d: path("M9 5a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0Zm8 0a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0ZM4 8h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2m14 8.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 18l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 19.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 18l-1.293-1.293a.999.999 0 1 1 1.414-1.414Z");
}

.q84w0bc6s {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 4h12a3 3 0 0 1 3 3v5a1 1 0 0 1-1 1h-3.981A2.993 2.993 0 0 0 13 16.019V20c-.002.252.028.507.09.751A1 1 0 0 1 12.121 22H6a3 3 0 0 1-3-3V7a3 3 0 0 1 3-3");
}

</style>
