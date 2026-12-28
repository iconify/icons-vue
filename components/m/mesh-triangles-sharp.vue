<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h4_t3-bct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:mesh-triangles-sharp" /></template>
<style>
.h4_t3-bct {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7.8042 3L18.0721 3L21.998 13.04L13.9318 20.9983L2.0016 16.9479L7.8042 3ZM12 11.5L7.8042 3M12 11.5L18.0721 3M12 11.5L21.998 13.04M12 11.5L13.9318 20.9983M12 11.5L2.0016 16.9479");
}

</style>
