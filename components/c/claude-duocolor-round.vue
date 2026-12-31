<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tvm5n6rnb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:claude-duocolor-round" /></template>
<style>
.tvm5n6rnb {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 12l-8.995-.314M12 12L4.638 6.651M12 12L7.816 3.028M12 12l1.679-8.638M12 12l6.321-6.546M12 12l8.863-1.563M12 12l8.964 2.07M12 12l7.048 5.914M12 12l4.4 7.621M12 12l-.155 8.899M12 12l-4.716 7.548M12 12l-6.881 4.818");
}

</style>
