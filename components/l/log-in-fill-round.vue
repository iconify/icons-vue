<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-03eacje"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:log-in-fill-round" /></template>
<style>
.l-03eacje {
  fill: currentColor;
  d: path("M12 2h3a5 5 0 0 1 5 5v10a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 22h-3a5 5 0 0 1-5-5v-2h2a2.999 2.999 0 0 0 5.121 2.121l3-3a3 3 0 0 0 0-4.242l-3-3A3 3 0 0 0 9 9H7V7a5 5 0 0 1 5-5m-.707 7.707a.999.999 0 1 1 1.414-1.414l3 3a1 1 0 0 1 0 1.414l-3 3a.999.999 0 1 1-1.414-1.414L12.586 13H5a1 1 0 0 1 0-2h7.586Z");
}

</style>
