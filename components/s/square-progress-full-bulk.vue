<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qebz58hxe"/><path class="en863z41b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-progress-full-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.en863z41b {
  d: path("M6.472 9.664a6.001 6.001 0 1 1 11.055 4.674A6.001 6.001 0 0 1 6.472 9.664m1.842 3.893a4.001 4.001 0 1 0 7.37-3.116a4.001 4.001 0 0 0-7.37 3.116");
}

.qebz58hxe {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Z");
}

</style>
