<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fr1xwgw7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:import-fill-sharp" /></template>
<style>
.fr1xwgw7c {
  fill: currentColor;
  d: path("M13 3v9.586l1.293-1.293a.999.999 0 1 1 1.414 1.414l-3 3a1 1 0 0 1-1.414 0l-3-3a.999.999 0 1 1 1.414-1.414L11 12.586V3a1 1 0 0 1 2 0M9 6v3a2.999 2.999 0 0 0-2.121 5.121l3 3a3 3 0 0 0 4.242 0l3-3A3 3 0 0 0 15 9V6h6a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1Z");
}

</style>
