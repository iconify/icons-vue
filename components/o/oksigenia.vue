<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="o2a0-y6lh"/><path class="syyz7jb6v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:oksigenia" /></template>
<style>
.o2a0-y6lh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m5.5 27.794l13.927-.139l2.079-2.46l1.974 3.291l2.668-6.132l3.153 7.38l1.801-2.218H42.5");
}

.syyz7jb6v {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m11.355 27.69l6.617-10.67l2.217 3.464l6.063-9.805l8.28 13.789M9.9 30.357l-4.192 6.964h36.446l-4.4-7.276");
}

</style>
