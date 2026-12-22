<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wotahwbsp"/><path class="tq9gybcsq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:agent-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.tq9gybcsq {
  d: path("M8.989 4.999c.134-.028.261-.107.375-.177a4.9 4.9 0 0 0 1.458-1.458c.07-.114.149-.241.177-.375L11 2.986a1 1 0 0 1 2 0l.001.003c.028.134.107.261.177.375a4.9 4.9 0 0 0 1.458 1.458c.114.07.241.149.375.177l.003.001a1 1 0 0 1 0 2l-.003.001c-.134.028-.261.107-.375.177a4.9 4.9 0 0 0-1.458 1.458c-.07.114-.149.241-.177.375L13 9.013V11a1 1 0 0 1-2 0V9.013l-.001-.002c-.028-.134-.107-.261-.177-.375a4.9 4.9 0 0 0-1.458-1.458c-.114-.07-.241-.149-.375-.177L8.986 7a1 1 0 0 1 0-2ZM8 17v-2a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0m8 0a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0ZM5 17H3a1 1 0 0 1 0-2h2a1 1 0 0 1 0 2m16-2a1 1 0 0 1 0 2h-2a1 1 0 0 1 0-2Z");
}

.wotahwbsp {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 13a3 3 0 0 1 3-3h10a3 3 0 0 1 3 3v6a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3Z");
}

</style>
