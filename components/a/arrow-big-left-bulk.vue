<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="izlt5lbbu"/><path class="fh0jwsn1l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:arrow-big-left-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.fh0jwsn1l {
  d: path("M21 14a2 2 0 0 1-2 2h-6v3c.001.203-.047.402-.14.582c-.371.712-1.242.835-1.932.549a2 2 0 0 1-.635-.424l-6-6a2.414 2.414 0 0 1 0-3.414l6-6c.182-.182.398-.326.635-.424c.69-.286 1.561-.163 1.932.549c.093.18.141.379.14.582v3h6a2 2 0 0 1 2 2Zm-2-4h-6a2 2 0 0 1-2-2V6.414l-5.293 5.293a.414.414 0 0 0 0 .586L11 17.586V16a2 2 0 0 1 2-2h6Z");
}

.izlt5lbbu {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21 14a2 2 0 0 1-2 2h-6v3c.001.203-.047.402-.14.582c-.371.712-1.242.835-1.932.549a2 2 0 0 1-.635-.424l-6-6a2.414 2.414 0 0 1 0-3.414l6-6c.182-.182.398-.326.635-.424c.69-.286 1.561-.163 1.932.549c.093.18.141.379.14.582v3h6a2 2 0 0 1 2 2Z");
}

</style>
