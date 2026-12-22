<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="es5s-obrj"/><path class="g-mnqp_cb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hand-grab-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.es5s-obrj {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21 9v6a7 7 0 0 1-7 7h-4a7 7 0 0 1-7-7v-3a3 3 0 0 1 4-2.829V9a3.001 3.001 0 0 1 5-2.236a3 3 0 0 1 4 0a3 3 0 0 1 3.225-.502A3 3 0 0 1 21 9");
}

.g-mnqp_cb {
  d: path("M7 12a1 1 0 0 0-2 0v3a5 5 0 0 0 5 5h4a5 5 0 0 0 5-5V9a1 1 0 0 0-2 0v3a1 1 0 0 1-2 0V9a1 1 0 0 0-2 0v3a1 1 0 0 1-2 0V9a1 1 0 0 0-2 0v6a1 1 0 0 1-2 0Zm0-2.829V9a3.001 3.001 0 0 1 5-2.236a3 3 0 0 1 4 0a3 3 0 0 1 3.225-.502A3 3 0 0 1 21 9v6a7 7 0 0 1-7 7h-4a7 7 0 0 1-7-7v-3a3 3 0 0 1 4-2.829");
}

</style>
