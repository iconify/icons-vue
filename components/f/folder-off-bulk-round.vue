<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rqbgdmb7b"/><path class="popaz21gp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:folder-off-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.popaz21gp {
  d: path("M1.293 3.707a.999.999 0 1 1 1.414-1.414l19 19a.999.999 0 1 1-1.414 1.414Z");
}

.rqbgdmb7b {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21.475 18.233L6.243 3H10c.265 0 .52.105.707.293L12.414 5H17a5 5 0 0 1 5 5v6a5 5 0 0 1-.525 2.233m-2.083 2.159c-.734.4-1.556.608-2.392.608H7a5 5 0 0 1-5-5V6c0-.797.314-1.558.879-2.121Z");
}

</style>
