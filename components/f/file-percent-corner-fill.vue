<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hqexccbdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-percent-corner-fill" /></template>
<style>
.hqexccbdx {
  fill: currentColor;
  d: path("M15 12a2.99 2.99 0 0 0-3 3v6a1 1 0 0 1-1 1H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293l6 6A1 1 0 0 1 20 9v2a1 1 0 0 1-1 1Zm-2-8v2a2 2 0 0 0 2 2h2Zm8.707 11.707l-6 6a.999.999 0 1 1-1.414-1.414l6-6a.999.999 0 1 1 1.414 1.414M15 14h.01a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2m6 8h-.01a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2");
}

</style>
