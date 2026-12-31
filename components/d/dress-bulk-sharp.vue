<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="es4o60buo"/><path class="zoty4-bai"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:dress-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.es4o60buo {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7.019 2.804A1 1 0 0 1 9 3c0 .796.316 1.559.879 2.121A3 3 0 0 0 15 3a1 1 0 0 1 1.981-.196l1 5a1 1 0 0 1-.087.643l-1.764 3.528l4.744 8.539A1 1 0 0 1 20 22H4a1 1 0 0 1-.874-1.486l4.744-8.539l-1.764-3.528a1 1 0 0 1-.087-.643Z");
}

.zoty4-bai {
  d: path("M9 11h6a1 1 0 0 1 0 2H9a1 1 0 0 1 0-2");
}

</style>
