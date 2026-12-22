<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hdwq3lnvl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:code-alt-fill-round" /></template>
<style>
.hdwq3lnvl {
  fill: currentColor;
  d: path("m14.976 3.217l-4 18a1 1 0 1 1-1.952-.434l4-18a1 1 0 1 1 1.952.434m-8.683 14.49l-5-5a1 1 0 0 1 0-1.414l5-5a.999.999 0 1 1 1.414 1.414L3.414 12l4.293 4.293a.999.999 0 1 1-1.414 1.414M17.707 6.293l5 5a1 1 0 0 1 0 1.414l-5 5a.999.999 0 1 1-1.414-1.414L20.586 12l-4.293-4.293a.999.999 0 1 1 1.414-1.414");
}

</style>
