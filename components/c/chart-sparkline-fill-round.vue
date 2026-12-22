<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wlw9ppnks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chart-sparkline-fill-round" /></template>
<style>
.wlw9ppnks {
  fill: currentColor;
  d: path("m16.338 9.45l-3.25 5.85a3.177 3.177 0 0 1-4.688 1a1.88 1.88 0 0 0-2.461.175l-2.232 2.232a.999.999 0 1 1-1.414-1.414l2.232-2.232A3.88 3.88 0 0 1 9.6 14.7a1.18 1.18 0 0 0 1.74-.371l3.459-6.227a3.83 3.83 0 1 1 1.539 1.348");
}

</style>
