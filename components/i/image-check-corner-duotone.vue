<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="k_9s92b0x"/><path class="lnt7u0iec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-check-corner-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.k_9s92b0x {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 5v7c-.191 0-.383 0-.571.036l-.019.003a4 4 0 0 0-2.242 1.129l-.812.812a1 1 0 0 1-1.036.237a4.007 4.007 0 0 0-4.784 5.794V21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2");
}

.lnt7u0iec {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.536 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v7M3 16l4-4a1.415 1.415 0 0 1 2 0l3 3q.072.072.152.132M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m3 10l2 2l4-4");
}

</style>
