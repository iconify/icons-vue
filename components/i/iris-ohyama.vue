<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="brcoh-ouw"/><path class="aubm2oxge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:iris-ohyama" /></template>
<style>
.aubm2oxge {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M23.312 31.75h3.213c2.332 0 3.629-2.698 2.172-4.519l-4.77-5.962c-1.457-1.82-.16-4.519 2.171-4.519h3.214");
}

.brcoh-ouw {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.5 14.75a9.25 9.25 0 0 1 15.79-6.54L24 10.919l2.71-2.71a9.25 9.25 0 0 1 13.94 12.092L24 42.501l-12-16l1.829-2.438c1.828-2.438 3.656-7.313-1.828-7.313H9.5v15m-4-15v15m13.812-15v15");
}

</style>
