<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nv1xs3bdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:ring-fill-sharp" /></template>
<style>
.nv1xs3bdi {
  fill: currentColor;
  d: path("M15 2c.265 0 .52.105.707.293l2 2a.998.998 0 0 1-.082 1.488l-3.278 2.622A7.002 7.002 0 0 1 12 22A7 7 0 0 1 9.653 8.403L6.375 5.781a.998.998 0 0 1-.082-1.488l2-2A1 1 0 0 1 9 2Zm-2.999 8h-.002a5 5 0 1 0 0 10.001A5 5 0 0 0 12 10");
}

</style>
