<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vlwi-4b6g"/><path class="wq-jzfqml"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:code-alt-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.vlwi-4b6g {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10.976 21.217a1 1 0 1 1-1.952-.434l4-18a1 1 0 1 1 1.952.434Z");
}

.wq-jzfqml {
  d: path("M1.293 12.707a1 1 0 0 1 0-1.414l5-5a.999.999 0 1 1 1.414 1.414L3.414 12l4.293 4.293a.999.999 0 1 1-1.414 1.414Zm21.414-1.414a1 1 0 0 1 0 1.414l-5 5a.999.999 0 1 1-1.414-1.414L20.586 12l-4.293-4.293a.999.999 0 1 1 1.414-1.414Z");
}

</style>
