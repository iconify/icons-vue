<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dvcigum9b"/><path class="popaz21gp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pencil-off-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.dvcigum9b {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m16.328 13.086l-5.414-5.414l2.379-2.379a3.828 3.828 0 0 1 5.414 5.414Zm-2.121 2.121l-5.5 5.5A1 1 0 0 1 8 21H4a1 1 0 0 1-1-1v-4c0-.265.105-.52.293-.707l5.5-5.5Z");
}

.popaz21gp {
  d: path("M1.293 3.707a.999.999 0 1 1 1.414-1.414l19 19a.999.999 0 1 1-1.414 1.414Z");
}

</style>
