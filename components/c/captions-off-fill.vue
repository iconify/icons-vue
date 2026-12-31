<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ycy7-2bra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:captions-off-fill" /></template>
<style>
.ycy7-2bra {
  fill: currentColor;
  d: path("m2.707 1.293l20 20a.999.999 0 1 1-1.414 1.414L18.586 20H5a3 3 0 0 1-3-3V7c0-.942.439-1.827 1.191-2.394L1.293 2.707a.999.999 0 1 1 1.414-1.414M21.923 17.68L8.243 4H19a3 3 0 0 1 3 3v10q0 .345-.077.68M7 9a1 1 0 0 0 0 2h2.586l-2-2Zm0 4a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Z");
}

</style>
