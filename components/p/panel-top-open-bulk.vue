<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xbfr8jbdo"/><path class="wdr6tnb2e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:panel-top-open-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.wdr6tnb2e {
  d: path("M4 8h16a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2m5.707 5.293L12 15.586l2.293-2.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0l-3-3a.999.999 0 1 1 1.414-1.414");
}

.xbfr8jbdo {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21 18a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3Z");
}

</style>
