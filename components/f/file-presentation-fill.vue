<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uwuaz1bnc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:file-presentation-fill" /></template>
<style>
.uwuaz1bnc {
  fill: currentColor;
  d: path("m13.707 2.293l6 6A1 1 0 0 1 20 9v6a3 3 0 0 1-3 3h-2.586l2.293 2.293a.999.999 0 1 1-1.414 1.414L12 18.414l-3.293 3.293a.999.999 0 1 1-1.414-1.414L9.586 18H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293M13 4v3a2 2 0 0 0 2 2h3Z");
}

</style>
