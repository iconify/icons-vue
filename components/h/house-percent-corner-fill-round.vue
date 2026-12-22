<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e0s76gbnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-percent-corner-fill-round" /></template>
<style>
.e0s76gbnu {
  fill: currentColor;
  d: path("M19.915 12H15a2.99 2.99 0 0 0-3 3v6a1 1 0 0 1-1 1H8a5 5 0 0 1-5-5v-5.185c0-1.442.622-2.813 1.708-3.763l3.999-3.5a5 5 0 0 1 6.586.001l4 3.499a5 5 0 0 1 1.601 2.744A1 1 0 0 1 19.915 12m1.792 3.707l-6 6a.999.999 0 1 1-1.414-1.414l6-6a.999.999 0 1 1 1.414 1.414M15 14h.01a1 1 0 0 1 0 2H15a1 1 0 0 1 0-2m6 8h-.01a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2");
}

</style>
