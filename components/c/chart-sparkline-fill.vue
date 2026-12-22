<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x-mx77bre"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-sparkline-fill" /></template>
<style>
.x-mx77bre {
  fill: currentColor;
  d: path("m16.338 9.45l-3.493 6.287A2.744 2.744 0 0 1 8.8 16.6l-1.012-.759a1 1 0 0 0-1.307.093l-2.774 2.773a.999.999 0 1 1-1.414-1.414l2.773-2.774a3 3 0 0 1 3.922-.278L10 15a.743.743 0 0 0 1.097-.234l3.702-6.664a3.83 3.83 0 1 1 1.539 1.348");
}

</style>
