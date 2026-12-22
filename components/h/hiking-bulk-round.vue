<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z14ppeb7z"/><path class="pcn9q_bjm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hiking-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.pcn9q_bjm {
  d: path("M12.158 4.221a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558M12 9v.586L14.414 12H16v-2a1 1 0 0 1 2 0v11a1 1 0 0 1-2 0v-7h-2a1 1 0 0 1-.707-.293L12 12.414v1.283l1.832 2.748A1 1 0 0 1 14 17v4a1 1 0 0 1-2 0v-3.697l-.808-1.212l-2.273 5.303a.999.999 0 1 1-1.838-.788L10 13.795V9a1 1 0 0 1 2 0");
}

.z14ppeb7z {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11 8a1 1 0 0 1 1 1v5a1 1 0 0 1-1 1H9a3 3 0 0 1-3-3v-1a3 3 0 0 1 3-3Z");
}

</style>
