<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ms_zc8xid"/><path class="wr4vhrb1h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:note-edit-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ms_zc8xid {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 12v3a3 3 0 0 0 3 3h3c.797 0 1.558-.315 2.12-.879l5.173-5.171a1 1 0 0 1 1.707.707V18a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3h5.343a1.002 1.002 0 0 1 .707 1.707L6.879 9.879A3 3 0 0 0 6 12");
}

.wr4vhrb1h {
  d: path("M8 12c0-.265.105-.52.293-.707L16.586 3a2 2 0 0 1 2.828 0L21 4.586a2 2 0 0 1 0 2.828l-2.292 2.293h-.001l-6 6A1 1 0 0 1 12 16H9a1 1 0 0 1-1-1Z");
}

</style>
