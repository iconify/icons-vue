<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ya1771b4c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-plus-corner-fill" /></template>
<style>
.ya1771b4c {
  fill: currentColor;
  d: path("M4.106 5.552C4.649 4.468 5.659 3.001 7 3h10c1.341.001 2.351 1.468 2.894 2.552l1 2v.001c.07.139.106.292.106.447v3.127a1 1 0 0 1-2 0V9H5v9a1 1 0 0 0 1 1h5.127a1 1 0 0 1 0 2H6a3 3 0 0 1-3-3V8c0-.155.036-.308.106-.447l1-2ZM19 15v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
