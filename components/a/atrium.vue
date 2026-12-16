<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="i2evs45rf"/><path class="sqzh21bys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:atrium" /></template>
<style>
.i2evs45rf {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M32.78 32.78c-1.241 1.243-16.324 1.243-17.566 0c-1.242-1.241-1.242-16.324 0-17.566s16.325-1.242 17.567 0s1.242 16.325 0 17.567");
}

.sqzh21bys {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M40.411 40.411c-2.785 2.785-30.037 2.785-32.822 0s-2.785-30.037 0-32.822s30.037-2.785 32.822 0s2.785 30.037 0 32.822");
}

</style>
