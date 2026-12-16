<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="b_4mt7qfs"/><path class="m7x1p1kdj"/><path class="aexl7zb6w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:trainkothai" /></template>
<style>
.aexl7zb6w {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m29.5 19.25l2.59 1.05q1.86.75 1.11 2.6l-4.45-1.8zm-13.45-5.44l2.78 1.12l-.75 1.85l-2.78-1.12zm4.18 1.69L23 16.62l-.74 1.85l-2.78-1.12zm4.17 1.68l2.78 1.13l-.75 1.85l-2.78-1.13zm-11.66-.51l20.95 8.47m-13.75-11.6l1.42-.82l1.85.75l.44 1.57");
}

.b_4mt7qfs {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 43L12.63 27.17c-4.51-6.28-3.076-15.027 3.203-19.54c6.28-4.511 15.027-3.078 19.539 3.202a14 14 0 0 1 0 16.337z");
}

.m7x1p1kdj {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m14.84 11.48l14.37 5.81q6.95 2.81 5.26 6.98l-2.7 2.69l-19.93-8.06z");
}

</style>
