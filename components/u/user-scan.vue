<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yh-g2kbsv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:user-scan" /></template>
<style>
.yh-g2kbsv {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 2L12 22M16 3L16 10M16 14L16 21M20 4L20 6M20 10L20 14M20 18L20 20M12 13L10 13C6.6863 13 4 15.6863 4 19L4 20C4 20.5523 4.4477 21 5 21L12 21M11 3C9.3431 3 8 4.3431 8 6C8 7.6569 9.3431 9 11 9");
}

</style>
