<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="aigcn2mlk"/><path class="jd3e5zbpl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:lectern-bulk-sharp" /></template>
<style>
.aigcn2mlk {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 10h18a1 1 0 0 1 .894 1.447l-2 4A1 1 0 0 1 19 16h-3v5a1 1 0 0 1-1 1H9a1 1 0 0 1-1-1v-5H5a1 1 0 0 1-.894-.553l-2-4A1 1 0 0 1 3 10");
}

.cuyn6tgcc {
  fill: currentColor;
}

.jd3e5zbpl {
  d: path("m13.932 4.518l2.775 2.775A1 1 0 0 1 17 8v3a1 1 0 0 1-2 0V8.414l-2.482-2.482a2 2 0 1 1 1.414-1.414M19 16H5a1 1 0 0 1 0-2h14a1 1 0 0 1 0 2m-1 6H6a1 1 0 0 1 0-2h12a1 1 0 0 1 0 2");
}

</style>
