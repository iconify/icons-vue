<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rouy9z-1f"/><path class="mit9jfbmb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:caret-down-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.mit9jfbmb {
  d: path("M15 9a1.416 1.416 0 0 1 1 2.414L13.414 14a2 2 0 0 1-2.828 0L8 11.414A1.416 1.416 0 0 1 9 9Zm-4.586 2L12 12.586L13.586 11Z");
}

.rouy9z-1f {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 9h6a1.416 1.416 0 0 1 1 2.414L13.414 14a2 2 0 0 1-2.828 0L8 11.414A1.416 1.416 0 0 1 9 9");
}

</style>
