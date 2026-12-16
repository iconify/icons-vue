<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="wxkc7kbcl"/><path class="p9jw56brn"/><path class="uraqwt77n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:sugi-pharmacy" /></template>
<style>
.p9jw56brn {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M15.244 9.769L9.805 19.772l3.93 7.463m1.271-5.518H28.78m-3.55-3.565v10.499c0 3.051-.583 4.275-2.162 6.09");
}

.uraqwt77n {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M25.23 27.472a3.31 3.31 0 0 1-3.313 3.312a3.31 3.31 0 0 1-3.312-3.312a3.31 3.31 0 0 1 3.312-3.313a3.31 3.31 0 0 1 3.312 3.313m5.457-2.738v6.868m6.55-7.304v8.574c0 2.978-.879 3.99-1.826 5.36");
}

.wxkc7kbcl {
  fill: none;
  stroke: currentColor;
  stroke-dashoffset: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.5 5.5h29c2.216 0 4 1.784 4 4v29c0 2.216-1.784 4-4 4h-29c-2.216 0-4-1.784-4-4v-29c0-2.216 1.784-4 4-4");
}

</style>
