<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ya9-1q0lk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:headset-off-fill-round" /></template>
<style>
.ya9-1q0lk {
  fill: currentColor;
  d: path("M4.043 9.156a8.003 8.003 0 0 1 14.351-3.965l2.899-2.898a.999.999 0 1 1 1.414 1.414l-19 19a.999.999 0 1 1-1.414-1.414L5.586 18H5a3 3 0 0 1-3-3v-3c0-1.287.824-2.433 2.043-2.844m2.039-.155A3 3 0 0 1 9 12v2.586l7.961-7.962A6 6 0 0 0 6.082 9.001M15 15v-.757l5.053-5.053A3.005 3.005 0 0 1 22 12v5a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22h-4a1 1 0 0 1 0-2h4a3.01 3.01 0 0 0 2.872-2.129A3 3 0 0 1 19 18h-1a3 3 0 0 1-3-3");
}

</style>
