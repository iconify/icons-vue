<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="he1yp-npu"/><path class="h47swp9yy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bug-off-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.h47swp9yy {
  d: path("m3.707 1.293l19 19a.999.999 0 1 1-1.414 1.414L13 13.414V18a1 1 0 0 1-2 0v-6.586L2.293 2.707a.999.999 0 1 1 1.414-1.414m2.586 10.414l-3-3a.999.999 0 1 1 1.414-1.414l3 3a.999.999 0 1 1-1.414 1.414M3 12h4a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m14.293-2.707l2-2a.999.999 0 1 1 1.414 1.414l-2 2l-.012.012l-1.367 1.367l-1.414-1.414l1.367-1.367zm-8.586 7.414l-3 3a.999.999 0 1 1-1.414-1.414l3-3a.999.999 0 1 1 1.414 1.414");
}

.he1yp-npu {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m10.003 4.761l-.708-.708A4 4 0 0 1 15.874 6H17a1 1 0 0 1 1 1v4.414l-.672.672ZM7 6l10.124 10.124A6 6 0 0 1 6 13V7a1 1 0 0 1 1-1");
}

</style>
