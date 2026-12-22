<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uieqa00vn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-close-corner-fill" /></template>
<style>
.uieqa00vn {
  fill: currentColor;
  d: path("m4.482 5.068l-.776-.776A3 3 0 0 1 5 4h14a3 3 0 0 1 1.294.292l-5.001 5.001c-.322.321-.817.707-1.293.707h-4c-.476 0-.971-.386-1.293-.707Zm-2.19.638l5.001 5.001c.712.72 1.668 1.292 2.707 1.293h4c1.04 0 1.993-.571 2.707-1.293l5.001-5.001A3 3 0 0 1 22 7v5.121a1 1 0 0 1-1.249.969a3 3 0 0 0-.747-.09h-3.995A2.985 2.985 0 0 0 13 16.009V19a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3V7a3 3 0 0 1 .292-1.294m14.415 9.587L18 16.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 18l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 19.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 18l-1.293-1.293a.999.999 0 1 1 1.414-1.414");
}

</style>
