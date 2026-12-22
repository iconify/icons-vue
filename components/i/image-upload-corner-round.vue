<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ss_373_-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:image-upload-corner-round" /></template>
<style>
.ss_373_-n {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v4.535M3 16l3-3a2.83 2.83 0 0 1 4 0l2 2q.072.072.152.132M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m9 10l-3-3l-3 3m3-3v6");
}

</style>
