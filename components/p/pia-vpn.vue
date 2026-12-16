<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="mdvjdgb8e"/><rect class="clm6pcbiq"/><path class="dclc7nbmm"/><path class="ummmhcclw"/><path class="fycmxtj9g"/><path class="wu17i2bsn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:pia-vpn" /></template>
<style>
.clm6pcbiq {
  width: 31.231px;
  height: 25.727px;
  x: 8.384px;
  y: 17.721px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 3px;
  ry: 3px;
}

.dclc7nbmm {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M13.352 17.721V15.11c.058-5.89 4.876-10.615 10.763-10.558c5.807.056 10.5 4.75 10.556 10.557v2.613");
}

.fycmxtj9g {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M21.449 14.555a6.1 6.1 0 0 0 2.563.655a6.1 6.1 0 0 0 2.562-.655");
}

.mdvjdgb8e {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M23.977 25.228a3.261 3.261 0 0 0-1.634 6.074l-1 4.64h5.312l-1-4.64a3.27 3.27 0 0 0 1.61-2.806v-.038a3.266 3.266 0 0 0-3.288-3.23");
}

.ummmhcclw {
  fill: currentColor;
  d: path("M21.108 10.932a.75.75 0 1 0-1.5 0a.75.75 0 0 0 1.5 0");
}

.wu17i2bsn {
  fill: currentColor;
  d: path("M27.666 10.182a.75.75 0 1 0 0 1.5a.75.75 0 0 0 0-1.5");
}

</style>
