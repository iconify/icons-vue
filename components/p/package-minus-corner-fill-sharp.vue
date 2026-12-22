<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="onrc1ybyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-minus-corner-fill-sharp" /></template>
<style>
.onrc1ybyl {
  fill: currentColor;
  d: path("M6 3h12c.379 0 .725.214.894.553l2 3.999v.001c.07.139.106.292.106.447v5a1 1 0 0 1-2 0V9H5v10h6.535a1 1 0 0 1 0 2H4a1 1 0 0 1-1-1V8c0-.155.036-.308.106-.447l2-4A1 1 0 0 1 6 3m15 13a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Z");
}

</style>
