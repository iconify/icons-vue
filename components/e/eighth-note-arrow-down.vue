<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wkehb2b6s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:eighth-note-arrow-down" /></template>
<style>
.wkehb2b6s {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 18C9 19.6569 7.6569 21 6 21C4.3431 21 3 19.6569 3 18C3 16.3431 4.3431 15 6 15C7.6569 15 9 16.3431 9 18ZM9 18L9 4C9 3.4477 9.4477 3 10 3C10.2652 3 10.5196 3.1054 10.7071 3.2929L14.1213 6.7071C14.6839 7.2697 15 8.0328 15 8.8284L15 11M18 15L18 21M15 18L18 21L21 18");
}

</style>
