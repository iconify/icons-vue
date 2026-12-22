<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lmhvsbb_h"/><path class="p7lprtxkt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:window-lock-corner-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.lmhvsbb_h {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 3h10a5 5 0 0 1 5 5v2.797a1 1 0 0 1-1.5.866a4.9 4.9 0 0 0-2.432-.668a5 5 0 0 0-4.295 2.325a4.94 4.94 0 0 0-.775 2.404a1 1 0 0 1-.164.494a5.03 5.03 0 0 0-.771 3.617a.998.998 0 0 1-.986 1.165H7a5 5 0 0 1-5-5V8a5 5 0 0 1 5-5");
}

.p7lprtxkt {
  d: path("M21 7a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm0 9.764A3 3 0 0 1 19 22h-2a3 3 0 0 1-2-5.236V16a3 3 0 1 1 6 0ZM19 16a1 1 0 0 0-2 0Z");
}

</style>
