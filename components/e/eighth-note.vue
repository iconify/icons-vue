<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-nqkz07t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:eighth-note" /></template>
<style>
.v-nqkz07t {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 18C12 19.6569 10.6569 21 9 21C7.3431 21 6 19.6569 6 18C6 16.3431 7.3431 15 9 15C10.6569 15 12 16.3431 12 18ZM12 18L12 4C12 3.4477 12.4477 3 13 3C13.2652 3 13.5196 3.1054 13.7071 3.2929L17.1213 6.7071C17.6839 7.2697 18 8.0328 18 8.8284L18 11");
}

</style>
