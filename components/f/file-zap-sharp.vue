<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v5p9d0bue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:file-zap-sharp" /></template>
<style>
.v5p9d0bue {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 22L4 22L4 2L14 2L20 8L20 13M14 2L14 8L20 8M18.2929 15.7071L15 19L19 19L15.7071 22.2929");
}

</style>
