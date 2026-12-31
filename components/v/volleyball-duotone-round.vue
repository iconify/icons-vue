<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bhwog2b5s"/><path class="soi5yl7es"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:volleyball-duotone-round" /></template>
<style>
.bhwog2b5s {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 21a9 9 0 0 1-9-9a9 9 0 0 1 9-9a9 9 0 0 1 9 9a9 9 0 0 1-9 9");
}

.ft5dv1b6b {
  fill: none;
}

.soi5yl7es {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 12a9 9 0 1 0 18 0a9 9 0 0 0-18 0m9 0c-2.2-2.6-2.6-5.8-1.6-8.86M12 12c3.352-.605 6.323.648 8.473 3.044M12 12c-1.152 3.205-3.723 5.152-6.873 5.816m4.81-10.527c3.2.1 7.52-.067 10.52 1.633m-3.345 3.647c-1.687 2.721-3.703 6.546-6.675 8.294m-1.486-4.721c-1.513-2.821-3.818-6.479-3.845-9.927");
}

</style>
