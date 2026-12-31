<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hgtsv7bqr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:diamond-progress-full-fill-sharp" /></template>
<style>
.hgtsv7bqr {
  fill: currentColor;
  d: path("M12.707 22.707a1 1 0 0 1-1.414 0l-10-10a1 1 0 0 1 0-1.414l10-10a1 1 0 0 1 1.414 0l10 10a1 1 0 0 1 0 1.414ZM20.586 12L12 3.414L3.414 12L12 20.586Zm-7.879-5.707l5 5a1 1 0 0 1 0 1.414l-5 5a1 1 0 0 1-1.414 0l-5-5a.997.997 0 0 1 0-1.414l5-5a.997.997 0 0 1 1.414 0");
}

</style>
