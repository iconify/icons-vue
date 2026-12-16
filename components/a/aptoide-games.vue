<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="sk0f2n_0c"/><path class="ic9mwpitn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:aptoide-games" /></template>
<style>
.ic9mwpitn {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M33.25 10.125h-4.625v4.625h-4.799v4.625h-4.433V24h-4.625v4.625h-4.625v4.625h4.625v4.625h4.625V42.5h9.232v-4.625h4.625V33.25h4.625v-4.625h4.607v-18.5h-4.607V5.5H33.25z");
}

.sk0f2n_0c {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M14.768 14.75v-4.625h-4.625V5.5H5.518v23.125h4.625V24h4.625v-4.625h4.625V14.75z");
}

</style>
