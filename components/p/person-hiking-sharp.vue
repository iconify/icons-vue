<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="u88mg2bly"/><path class="ec2jk3bsy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:person-hiking-sharp" /></template>
<style>
.ec2jk3bsy {
  fill: currentColor;
  d: path("M15 3C15 4.1046 14.1046 5 13 5C11.8954 5 11 4.1046 11 3C11 1.8954 11.8954 1 13 1C14.1046 1 15 1.8954 15 3Z");
  stroke: none;
}

.gp_8x1bzb {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

.u88mg2bly {
  d: path("M11 14L6 14L6 8L12 8L14.5 12L18 12M12 8L11 14L13 17.5L14.0179 22.8118M18 8L18 23M8.8913 17.5145L8 19L5.8504 22.4738");
}

</style>
