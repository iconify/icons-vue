<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="riis51qtn"/><path class="vy4ktsb-u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:compass-down-right-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.riis51qtn {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12");
}

.vy4ktsb-u {
  d: path("M13 5a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0Zm-.275 7.725l-.706-3.529a1.001 1.001 0 0 1 1.962-.392l1 5a1 1 0 0 1-1.177 1.177l-5-1a1.001 1.001 0 0 1 .392-1.962ZM5 11a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm14 2a1 1 0 0 1 0-2h2a1 1 0 0 1 0 2Zm-8 6a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0Z");
}

</style>
