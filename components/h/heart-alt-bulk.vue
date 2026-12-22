<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z924mpbyw"/><path class="uzfgtq6-w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:heart-alt-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.uzfgtq6-w {
  d: path("m12 5.586l.293-.293a5.243 5.243 0 0 1 7.414 7.414l-6 6a2.414 2.414 0 0 1-3.414 0l-6-6a5.243 5.243 0 0 1 7.414-7.414Zm-1.707 1.121a3.243 3.243 0 0 0-4.586 4.586l6 6a.414.414 0 0 0 .586 0l6-6a3.243 3.243 0 0 0-4.586-4.586l-1 1a1 1 0 0 1-1.414 0Z");
}

.z924mpbyw {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12 5.586l.293-.293a5.243 5.243 0 0 1 7.414 7.414l-6 6a2.414 2.414 0 0 1-3.414 0l-6-6a5.243 5.243 0 0 1 7.414-7.414Z");
}

</style>
