<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oojkidbxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:clipboard-close-corner-fill-round" /></template>
<style>
.oojkidbxx {
  fill: currentColor;
  d: path("M13 2c1.299 0 2.451.837 2.854 2.072A5.01 5.01 0 0 1 20 9v3a1 1 0 0 1-2 0V9a3.006 3.006 0 0 0-2.21-2.895A3 3 0 0 1 13 8h-2a3 3 0 0 1-2.79-1.895A3.006 3.006 0 0 0 6 9v8a3 3 0 0 0 3 3h3a1 1 0 0 1 0 2H9a5 5 0 0 1-5-5V9a5.006 5.006 0 0 1 4.146-4.928A3 3 0 0 1 11 2Zm3.707 13.293L18 16.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 18l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 19.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 18l-1.293-1.293a.999.999 0 1 1 1.414-1.414");
}

</style>
