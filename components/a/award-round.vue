<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mb_ahsskn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:award-round" /></template>
<style>
.mb_ahsskn {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M6 9a6 6 0 1 0 12 0A6 6 0 0 0 6 9m8 6l1.368 4.103a.828.828 0 0 1-1.157 1.003l-1.317-.659a2 2 0 0 0-1.788 0l-1.317.659a.828.828 0 0 1-1.157-1.003L10 15");
}

</style>
