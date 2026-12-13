<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y6oqltbbt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:user-scan-sharp" /></template>
<style>
.y6oqltbbt {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 1L12 23M16 2L16 11M16 13L16 22M20 3L20 7M20 9L20 15M20 17L20 21M12 13L10 13C6.6863 13 4 15.6863 4 19L4 21L12 21M12 3L11 3C9.3431 3 8 4.3431 8 6C8 7.6569 9.3431 9 11 9L12 9");
}

</style>
