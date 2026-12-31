<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qk77w4byh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-minus-corner-fill" /></template>
<style>
.qk77w4byh {
  fill: currentColor;
  d: path("M20.618 7H3.382l.724-1.447C4.649 4.469 5.658 3.001 7 3h10c1.341.001 2.351 1.468 2.894 2.552ZM21 13a1 1 0 0 1-1 1h-5a2.94 2.94 0 0 0-1.709.531a2.998 2.998 0 0 0-.281 4.72A1 1 0 0 1 12.347 21H6a3 3 0 0 1-3-3V9h18Zm-6 3h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
