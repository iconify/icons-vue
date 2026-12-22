<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i-bwmjr7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:star-off-fill-round" /></template>
<style>
.i-bwmjr7l {
  fill: currentColor;
  d: path("m2.707 2.293l19 19a.999.999 0 1 1-1.414 1.414l-1.731-1.731a1.51 1.51 0 0 1-1.904.471L12 19.118l-4.658 2.329a1.508 1.508 0 0 1-2.164-1.598l.751-4.506L2 11.414a1.499 1.499 0 0 1 .849-2.545l3.155-.451l-4.711-4.711a.999.999 0 1 1 1.414-1.414m6.629 3.8l1.322-2.646a1.5 1.5 0 0 1 2.684 0l2.318 4.637l5.491.785A1.499 1.499 0 0 1 22 11.414l-3.672 3.672Z");
}

</style>
