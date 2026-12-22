<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ul3_agbue"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-upload-corner-fill" /></template>
<style>
.ul3_agbue {
  fill: currentColor;
  d: path("M14 5v9.336c0 .265-.105.52-.293.707l-.832.832a3.006 3.006 0 0 0-.091 4.155a1 1 0 0 1-.215 1.527A2.94 2.94 0 0 1 11 22H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6a3 3 0 0 1 3 3m6.293 13.707L19 17.414V21a1 1 0 0 1-2 0v-3.586l-1.293 1.293a.999.999 0 1 1-1.414-1.414l3-3a1 1 0 0 1 1.414 0l3 3a.999.999 0 1 1-1.414 1.414");
}

</style>
