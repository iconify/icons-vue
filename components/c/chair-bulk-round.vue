<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xwf_o1b9x"/><path class="huo3d1kkp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chair-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.huo3d1kkp {
  d: path("M7 12h10a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2m1 9a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0Zm10 0a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0Z");
}

.xwf_o1b9x {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M17.919 12.144A3 3 0 0 1 17 18H7a3 3 0 0 1-.919-5.856l.564-5.642A5 5 0 0 1 11.62 2h.76a5 5 0 0 1 4.975 4.502Z");
}

</style>
