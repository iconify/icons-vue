<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ag1qxub4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:table-x-sharp" /></template>
<style>
.ag1qxub4q {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 21L3 21L3 3L21 3L21 12M3 9L21 9M3 15L12 15M9 9L9 21M14.7071 14.7071L21.2929 21.2929M21.2929 14.7071L14.7071 21.2929");
}

</style>
