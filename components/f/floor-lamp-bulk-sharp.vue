<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ee_a0bcdm"/><path class="h77stqb5o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:floor-lamp-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ee_a0bcdm {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M15 2c.4 0 .762.238.919.606l3 7A.997.997 0 0 1 18 11H6a1 1 0 0 1-.919-1.394l3-7A1 1 0 0 1 9 2Z");
}

.h77stqb5o {
  d: path("M8 20h3V10a1 1 0 0 1 2 0v10h3a1 1 0 0 1 0 2H8a1 1 0 0 1 0-2");
}

</style>
