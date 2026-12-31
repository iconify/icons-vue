<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="boh3vniec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hand-truck-fill" /></template>
<style>
.boh3vniec {
  fill: currentColor;
  d: path("M3.614 2a3 3 0 0 1 2.809 1.947l4.52 12.054a3 3 0 0 1 2.355 1.069l6.714-2.518a1 1 0 1 1 .702 1.873l-6.715 2.518a3 3 0 0 1-5.671 1.421a3 3 0 0 1 .742-3.662L4.55 4.649A1 1 0 0 0 3.614 4H3a1 1 0 0 1 0-2Zm11.014 12.435a2 2 0 0 1-2.575-1.17L9.947 7.647a2 2 0 0 1 1.17-2.575l5.618-2.107a2 2 0 0 1 2.575 1.171l2.107 5.618a2 2 0 0 1-1.171 2.575Zm-3.979 3.629a1 1 0 1 0 .702 1.872a1 1 0 0 0-.702-1.872");
}

</style>
