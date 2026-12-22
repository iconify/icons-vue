<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kkyprpbjx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-percent-corner-fill-sharp" /></template>
<style>
.kkyprpbjx {
  fill: currentColor;
  d: path("M15 12a2.99 2.99 0 0 0-3 3v6a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1h8c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1Zm-2-8v4h4Zm8.707 11.707l-6 6a.999.999 0 1 1-1.414-1.414l6-6a.999.999 0 1 1 1.414 1.414M15 14h.01a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2m6 8h-.01a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2");
}

</style>
