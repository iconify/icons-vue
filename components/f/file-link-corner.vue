<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="scfn2qe8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-link-corner" /></template>
<style>
.scfn2qe8g {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h1.291M19 11V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4m-4 12a3 3 0 0 1 0-6m3 0a3 3 0 0 1 0 6m-3-3h3");
}

</style>
