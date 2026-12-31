<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="efvgcccph"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:sock-fill-round" /></template>
<style>
.efvgcccph {
  fill: currentColor;
  d: path("M14 6H4V5a3 3 0 0 1 3-3h4a3 3 0 0 1 3 3Zm.072 2c.125.554.405 1.062.807 1.464l2.828 2.829a5.6 5.6 0 0 1 1.279 1.913c.758 1.939.167 4.055-1.279 5.501a5.6 5.6 0 0 1-1.567 1.11c-1.24.59-2.65.671-3.934.169a5.6 5.6 0 0 1-1.913-1.279l-4.829-4.828A5 5 0 0 1 4 11.343V8Z");
}

</style>
