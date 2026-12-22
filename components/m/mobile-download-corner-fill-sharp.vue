<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m_v9-a7ct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-download-corner-fill-sharp" /></template>
<style>
.m_v9-a7ct {
  fill: currentColor;
  d: path("M3 2h10a1 1 0 0 1 1 1v11.336c0 .265-.105.52-.293.707l-.832.832a3.006 3.006 0 0 0 0 4.25l.168.168A1 1 0 0 1 12.336 22H3a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1m14.293 19.707l-3-3a1 1 0 0 1 1.414-1.414L17 18.586V15a1 1 0 0 1 2 0v3.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0");
}

</style>
