<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="pncuaabpo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:woz" /></template>
<style>
.pncuaabpo {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m33.623 14.551l-5.847 9.374v-9.374H16.404l-5.847 9.374v-9.374H4.582v18.954h9.959l7.26-11.64v11.64h9.959l11.822-18.954z");
}

</style>
