<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kp-mrjtuk"/><path class="oxlegdb9v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-foldable-bulk" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.kp-mrjtuk {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M22 6.509v10.982a3 3 0 0 1-2.176 2.885l-5.415 1.547a2 2 0 0 1-.549.077h-3.72q-.28 0-.549-.077l-5.415-1.547A3 3 0 0 1 2 17.491V6.509a3 3 0 0 1 2.176-2.885l5.415-1.547Q9.86 2 10.14 2h3.72q.28 0 .549.077l5.415 1.547A3 3 0 0 1 22 6.509");
}

.oxlegdb9v {
  d: path("M13 21a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0ZM6.01 6a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2Z");
}

</style>
