<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q4i42_9ip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:seesaw-sharp" /></template>
<style>
.q4i42_9ip {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M1.2873 11.3854L2 11.1716L22 5.1716L22.7117 4.9581M12 8.1716L18 19L6 19Z");
}

</style>
