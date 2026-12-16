<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="h7l63ibwg"/><path class="r_6wyjboo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:motorola-global-connect" /></template>
<style>
.h7l63ibwg {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.099 27.824a21.922 14.275 45 0 1-14.275 14.275A21.922 14.275 45 0 1 5.902 20.177A21.922 14.275 45 0 1 20.177 5.902m6.336-.402c8.837 0 16 7.163 16 16m-16-10c5.523 0 10 4.477 10 10");
}

.r_6wyjboo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M26.513 17.5a4 4 0 0 1 4 4");
}

</style>
