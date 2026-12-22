<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fz2etbbcy"/><path class="a919jnbyb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:label-bulk-sharp" /></template>
<style>
.a919jnbyb {
  d: path("M14 5c.265 0 .52.105.707.293l6 6a1 1 0 0 1 0 1.414l-6 6A1 1 0 0 1 14 19H4a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1ZM5 7v10h8.586l5-5l-5-5Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.fz2etbbcy {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 5h10c.265 0 .52.105.707.293l6 6a1 1 0 0 1 0 1.414l-6 6A1 1 0 0 1 14 19H4a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1");
}

</style>
