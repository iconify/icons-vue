<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ddrothb-q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:headphones-off-fill-sharp" /></template>
<style>
.ddrothb-q {
  fill: currentColor;
  d: path("m6.414 20l-2.707 2.707a.999.999 0 1 1-1.414-1.414L3.586 20H3a1 1 0 0 1-1-1v-7a1 1 0 0 1 1-1h1.061a8.003 8.003 0 0 1 13.386-4.861l3.846-3.846a.999.999 0 1 1 1.414 1.414Zm-.332-9H8a1 1 0 0 1 1 1v2.586l7.032-7.032A6.004 6.004 0 0 0 6.082 11M15 19v-4.757L18.243 11H21a1 1 0 0 1 1 1v7a1 1 0 0 1-1 1h-5a1 1 0 0 1-1-1");
}

</style>
