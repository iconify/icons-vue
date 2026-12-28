<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path clip-rule="evenodd" class="hv9e5-boa"/><path class="l79a_3byv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:square-inset-sharp-fill" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.hv9e5-boa {
  fill-rule: evenodd;
  d: path("M2 3C2 2.4477 2.4477 2 3 2L21 2C21.5523 2 22 2.4477 22 3L22 21C22 21.5523 21.5523 22 21 22L3 22C2.4477 22 2 21.5523 2 21ZM7 15.5858L4 18.5858L5.4142 20L8.4142 17L15.5858 17L18.5858 20L20 18.5858L17 15.5858L17 8.4142L20 5.4142L18.5858 4L15.5858 7L8.4142 7L5.4142 4L4 5.4142L7 8.4142Z");
}

.l79a_3byv {
  d: path("M9 9L15 9L15 15L9 15Z");
}

</style>
