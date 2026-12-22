<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g4v_kikwi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-download-corner-fill-sharp" /></template>
<style>
.g4v_kikwi {
  fill: currentColor;
  d: path("M18 12h-.018c-.79 0-1.548.314-2.106.874l-3.001 3.001a3.006 3.006 0 0 0 0 4.25l.168.168A1 1 0 0 1 12.336 22H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1h8c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2.121a1 1 0 0 1-1.249.969A3 3 0 0 0 18 12m-5-8v4h4Zm4.293 17.707l-3-3a1 1 0 0 1 1.414-1.414L17 18.586V15a1 1 0 0 1 2 0v3.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0");
}

</style>
