<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xp0npcckl"/><path class="glocanv3z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:tag-off-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.glocanv3z {
  d: path("m1.293 21.293l20-20a.999.999 0 1 1 1.414 1.414l-20 20a.999.999 0 1 1-1.414-1.414M7.158 8.221a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558");
}

.xp0npcckl {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m16.707 7.293l-9.414 9.414l-3-3C3.335 12.748 3 11.317 3 10V8a5 5 0 0 1 5-5h2c1.317 0 2.748.335 3.707 1.293Zm1.198 3.045l.751-.751a5.25 5.25 0 0 1-.949 6.12l-2 2a5.25 5.25 0 0 1-6.12.949Z");
}

</style>
