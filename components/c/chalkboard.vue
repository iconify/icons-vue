<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="tfbebcknf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:chalkboard" /></template>
<style>
.tfbebcknf {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.5 20.638v-9.602c-1.699-1.685-2.634-2.635-4.32-4.32H9.82l-4.32 4.32v25.928l4.32 4.32h28.36c1.686-1.685 2.621-2.635 4.32-4.32V25.792h-9.272v5.054l-2.879 2.88H19.955l13.273-17.781v4.693zM13.49 31.681V16.866l2.88-2.88h10.322z");
}

</style>
