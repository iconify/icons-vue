<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ees1wrbdd"/><path class="qd1xr5ifa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:trademark-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ees1wrbdd {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12 8a1.002 1.002 0 0 1 1.707-.707L17 10.586l3.293-3.293A1 1 0 0 1 22 8v8a1 1 0 0 1-2 0v-5.586l-2.293 2.293a1 1 0 0 1-1.414 0L14 10.414V16a1 1 0 0 1-2 0Z");
}

.qd1xr5ifa {
  d: path("M6 7h3a1 1 0 0 1 0 2H7v7a1 1 0 0 1-2 0V9H3a1 1 0 0 1 0-2Z");
}

</style>
