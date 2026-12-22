<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-ue64b3l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:list-close-fill-sharp" /></template>
<style>
.h-ue64b3l {
  fill: currentColor;
  d: path("M3 5h11a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m0 5h9a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2m13.707 2.293L18 13.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 15l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 16.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 15l-1.293-1.293a.999.999 0 1 1 1.414-1.414M3 15h7a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2");
}

</style>
