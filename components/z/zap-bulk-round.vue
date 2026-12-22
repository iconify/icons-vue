<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a52_lwn5o"/><path class="roi0-cbdi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:zap-bulk-round" /></template>
<style>
.a52_lwn5o {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m8.592 7.877l3.13-3.934A1.697 1.697 0 0 1 14.75 5v3a.997.997 0 0 0 1 1H17a1.966 1.966 0 0 1 1.538 3.188l-6.26 7.869A1.699 1.699 0 0 1 9.25 19v-3a.997.997 0 0 0-1-1H7a1.966 1.966 0 0 1-1.538-3.188Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.roi0-cbdi {
  d: path("M11.722 3.943A1.697 1.697 0 0 1 14.75 5v3a.997.997 0 0 0 1 1H17a1.966 1.966 0 0 1 1.538 3.188l-6.26 7.869A1.699 1.699 0 0 1 9.25 19v-3a.997.997 0 0 0-1-1H7a1.966 1.966 0 0 1-1.538-3.188ZM7.073 13H8.25a3 3 0 0 1 3 3v2.136L16.927 11H15.75a3 3 0 0 1-3-3V5.864Z");
}

</style>
