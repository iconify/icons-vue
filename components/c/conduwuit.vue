<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="su538kb7r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:conduwuit" /></template>
<style>
.su538kb7r {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M33.028 28.514c2.806 10.473 14.258-.452 7.222-4.514m-7.222-4.514c2.806-10.473 14.258.452 7.222 4.514m-25.278 4.514C12.166 38.987.714 28.062 7.75 24m7.222-4.514C12.166 9.013.714 19.938 7.75 24m7.222-4.514h18.056m-.066 9.028h-17.99m2.806 0l12.444-9.028");
}

</style>
