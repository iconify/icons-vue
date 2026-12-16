<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<rect transform="rotate(-45.148 24 24)" class="z2x0e1bcb"/><path class="mntpxibsq"/><circle class="qpf5y2bnw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:gakumas" /></template>
<style>
.mntpxibsq {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M13.035 13.39L34.66 34.723l-9.263-9.116M15.085 36.653L25.71 26.065m-6.109 15.081L30.236 30.51m4.802 3.674c-4.98-7.173 3.206-13.908 9.471-10.077M26.37 16.045l9.061 9.06M17.125 13.762c3.148-1.029 5.852-2.807 6.748-6.749c.004-.015.037-.015.04 0c.544 3.78 3.17 6.272 6.747 6.749c.015.002.015.035 0 .038c-3.591.885-6.003 3.017-6.748 6.749c-.003.015-.035.014-.039 0c-.94-3.698-3.165-5.682-6.748-6.749c-.014-.004-.01-.028 0-.038");
}

.qpf5y2bnw {
  cx: 14.656px;
  cy: 24.709px;
  r: 3.877px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.z2x0e1bcb {
  width: 30.514px;
  height: 30.514px;
  x: 8.742px;
  y: 8.743px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 2.622px;
  ry: 2.622px;
}

</style>
