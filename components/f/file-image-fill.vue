<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mtjz7ndkm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-image-fill" /></template>
<style>
.mtjz7ndkm {
  fill: currentColor;
  d: path("M19.707 8.293A1 1 0 0 1 20 9v8.586l-4.293-4.293a2.414 2.414 0 0 0-3.414 0l-2 2a.414.414 0 0 1-.586 0a2.41 2.41 0 0 0-3.414 0L4 17.586V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293ZM18 9l-5-5v3a2 2 0 0 0 2 2ZM7 10a2 2 0 1 0 3.999.001A2 2 0 0 0 7 10m12.707 10.121l.055.051A3 3 0 0 1 17 22H7a3 3 0 0 1-2.762-1.828l.055-.051l3.414-3.414a.414.414 0 0 1 .586 0a2.41 2.41 0 0 0 3.414 0l2-2a.414.414 0 0 1 .586 0Z");
}

</style>
