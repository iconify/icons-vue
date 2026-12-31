<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rf47gcgwz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:square-play-fill-round" /></template>
<style>
.rf47gcgwz {
  fill: currentColor;
  d: path("M7 2h10a5 5 0 0 1 5 5v10a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5m2 8v4c0 .428.121.845.355 1.204c.699 1.07 2.146 1.33 3.2.628l3-2a2.202 2.202 0 0 0 0-3.664l-3-2c-1.054-.702-2.501-.442-3.2.628A2.2 2.2 0 0 0 9 10");
}

</style>
