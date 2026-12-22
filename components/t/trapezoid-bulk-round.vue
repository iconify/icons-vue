<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qan6rqgmb"/><path class="sdny8tqtg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:trapezoid-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.qan6rqgmb {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.217 4.024l7.434 1.652A3 3 0 0 1 22 8.604v6.792a3 3 0 0 1-2.349 2.928L5.169 21.542A2.604 2.604 0 0 1 2 19V5a2.604 2.604 0 0 1 3.169-2.542Z");
}

.sdny8tqtg {
  d: path("M19.651 5.676A3 3 0 0 1 22 8.604v6.792a3 3 0 0 1-2.349 2.928L5.169 21.542A2.604 2.604 0 0 1 2 19V5a2.604 2.604 0 0 1 3.169-2.542ZM4.735 4.41A.602.602 0 0 0 4 5v14a.603.603 0 0 0 .735.59l14.482-3.218c.457-.102.783-.508.783-.976V8.604c0-.468-.326-.874-.783-.976Z");
}

</style>
