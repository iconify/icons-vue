<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="tn79-jbki"/><path class="gisq54-fy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-braces-duotone" /></template>
<style>
.ft5dv1b6b {
  fill: none;
}

.gisq54-fy {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4m-9 3a1 1 0 0 0-1 1v.586a1 1 0 0 1-.293.707L8.5 14.5a.707.707 0 0 0 0 1l.207.207a1 1 0 0 1 .293.707V17a1 1 0 0 0 1 1m4-6a1 1 0 0 1 1 1v.586a1 1 0 0 0 .293.707l.207.207a.707.707 0 0 1 0 1l-.207.207a1 1 0 0 0-.293.707V17a1 1 0 0 1-1 1");
}

.tn79-jbki {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13 3l.034.034q-.01-.01-.022-.004a.02.02 0 0 0-.012.018V7a2 2 0 0 0 2 2h3.952a.02.02 0 0 0 .018-.012q.006-.012-.004-.022L19 9v10a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2Z");
}

</style>
