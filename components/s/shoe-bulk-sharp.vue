<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ru52leebs"/><path class="gmiwumgfi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:shoe-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gmiwumgfi {
  d: path("M9.707 10.707a.999.999 0 1 1-1.414-1.414l2-2a.999.999 0 1 1 1.414 1.414Zm3 3a.999.999 0 1 1-1.414-1.414l2-2a.999.999 0 1 1 1.414 1.414ZM22 18a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-4a1 1 0 0 1 2 0v3h16v-2a1 1 0 0 1 2 0Z");
}

.ru52leebs {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 18V7a1.002 1.002 0 0 1 1.707-.707c.545.544 1.342 1.193 2.169 1.09c.96-.121 1.798-1.198 2.292-1.938a1 1 0 0 1 1.472-.213l5.784 4.82c2.058.315 4.775.922 5.974 2.801c.409.642.602 1.389.602 2.147v3a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1");
}

</style>
