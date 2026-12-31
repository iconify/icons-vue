<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g15h05zst"/><path class="n70r1obxt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pentagon-check-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.g15h05zst {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M16.472 22H7.528a3 3 0 0 1-2.895-2.211l-2.247-8.24a3 3 0 0 1 1.053-3.157l6.719-5.226a3 3 0 0 1 3.684 0l6.719 5.226a3 3 0 0 1 1.053 3.157l-2.247 8.24A3 3 0 0 1 16.472 22");
}

.n70r1obxt {
  d: path("m11 13.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a.999.999 0 1 1 1.414-1.414Z");
}

</style>
