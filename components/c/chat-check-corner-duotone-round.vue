<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="wl4il2bqo"/><path class="e933yjbep"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-check-corner-duotone-round" /></template>
<style>
.e933yjbep {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 17H9c-1.281 0-2.36.36-3 1l-1 1c-.738.738-2-.524-2-2V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v5m-6 6l2 2l4-4");
}

.ft5dv1b6b {
  fill: none;
}

.wl4il2bqo {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 3h10a4 4 0 0 1 4 4v5c-.191 0-.383 0-.571.036l-.019.003a4 4 0 0 0-2.242 1.129l-.812.812a1 1 0 0 1-1.036.237A4.005 4.005 0 0 0 11.121 17H9c-1.055 0-2.225.228-3 1l-1 1c-.738.738-2-.524-2-2V7a4 4 0 0 1 4-4");
}

</style>
