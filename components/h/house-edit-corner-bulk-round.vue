<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y9bv1v0nw"/><path class="vddrqkb7g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-edit-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.vddrqkb7g {
  d: path("M13 18c0-.265.105-.52.293-.707L16.586 14a2 2 0 0 1 2.828 0L21 15.586a2 2 0 0 1 0 2.828l-3.293 3.293A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1Z");
}

.y9bv1v0nw {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m15.875 11.875l-4 4A3 3 0 0 0 11 18v3a1 1 0 0 1-1 1H8a5 5 0 0 1-5-5v-5.185c0-1.442.622-2.813 1.708-3.763l3.999-3.5a5 5 0 0 1 6.586.001l4 3.499a4.9 4.9 0 0 1 1.379 1.982a1 1 0 0 1-1.367 1.257a2.95 2.95 0 0 0-1.808-.254c-.616.1-1.184.394-1.622.838");
}

</style>
