<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tdrcqv09c"/><path class="earhj5qkh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:play-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.earhj5qkh {
  d: path("M19.12 8.608a4 4 0 0 1 0 6.784l-8 5A4.001 4.001 0 0 1 5 17V7a4 4 0 0 1 6.12-3.392ZM7 7v10a2 2 0 0 0 3.06 1.696l8-5a1.998 1.998 0 0 0 0-3.392l-8-5A2 2 0 0 0 7 7");
}

.tdrcqv09c {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m11.12 3.608l8 5a4 4 0 0 1 0 6.784l-8 5A4.001 4.001 0 0 1 5 17V7a4 4 0 0 1 6.12-3.392");
}

</style>
