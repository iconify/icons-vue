<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="mnbraz08z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:regex-crossword-alt" /></template>
<style>
.mnbraz08z {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M40.888 33.75c-.293.507-16.303 9.75-16.888 9.75S7.405 34.257 7.113 33.75s-.293-18.993 0-19.5C7.405 13.743 23.415 4.5 24 4.5s16.595 9.244 16.888 9.75c.292.507.292 18.993 0 19.5M11.32 24h25.363M17.66 13.018l12.682 21.964m0-21.964L17.661 34.982");
}

</style>
