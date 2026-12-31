<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tl-m3ln6q"/><path class="rkfysm5xn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pentagon-help-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.rkfysm5xn {
  d: path("M9 12a3 3 0 1 1 3 3a1 1 0 0 1 0-2a1.001 1.001 0 0 0 .707-1.707a1 1 0 0 0-1.094-.215A.99.99 0 0 0 11 12a1 1 0 0 1-2 0m3 4h.01a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2");
}

.tl-m3ln6q {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.614 2.211l9 7a1 1 0 0 1 .351 1.052l-3 11A1 1 0 0 1 18 22H6a1 1 0 0 1-.965-.737l-3-11a1 1 0 0 1 .351-1.052l9-7a1 1 0 0 1 1.228 0");
}

</style>
