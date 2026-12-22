<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="btahwjcec"/><path class="ik13q-bgm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tree-pine-bulk-round" /></template>
<style>
.btahwjcec {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m7.937 4.97l2.189-1.751a3 3 0 0 1 3.748 0l2.189 1.751a1.7 1.7 0 0 1-.01 2.669l2.24 2.24a1.828 1.828 0 0 1-.916 3.084l2.916 2.916A1.827 1.827 0 0 1 19 19H5a1.827 1.827 0 0 1-1.293-3.121l2.916-2.916a1.829 1.829 0 0 1-.916-3.084l2.24-2.24a1.702 1.702 0 0 1-.01-2.669");
}

.cuyn6tgcc {
  fill: currentColor;
}

.ik13q-bgm {
  d: path("M13 18v3a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0");
}

</style>
