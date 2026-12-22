<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bpcdbyv4l"/><path class="ik13q-bgm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tree-pine-bulk" /></template>
<style>
.bpcdbyv4l {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m7.156 5.594l3.595-2.875a2 2 0 0 1 2.498 0l3.595 2.875c.395.317.582.826.483 1.323c-.1.496-.474.896-.961 1.035L19 10.586A1.416 1.416 0 0 1 18 13h-.586L21 16.586A1.416 1.416 0 0 1 20 19H4a1.416 1.416 0 0 1-1-2.414L6.586 13H6a1.416 1.416 0 0 1-1-2.414l2.634-2.634a1.35 1.35 0 0 1-.96-1.031a1.36 1.36 0 0 1 .482-1.327");
}

.cuyn6tgcc {
  fill: currentColor;
}

.ik13q-bgm {
  d: path("M13 18v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0");
}

</style>
