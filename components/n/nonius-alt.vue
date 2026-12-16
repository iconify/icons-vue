<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<circle class="a5a19n9uu"/><path class="v1b6xiluh"/><path class="fu2iv0m8f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:nonius-alt" /></template>
<style>
.a5a19n9uu {
  cx: 24px;
  cy: 24.002px;
  r: 2.811px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.fu2iv0m8f {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21.107 17.93h5.867v12.141h-5.867z");
}

.v1b6xiluh {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12 17.93a6.07 6.07 0 0 0 0 12.14h24a6.07 6.07 0 0 0 0-12.14z");
}

</style>
