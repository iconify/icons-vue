<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="oxhi9fe-c"/><path class="jdl4ogbxa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:sourcenext-supersecurity" /></template>
<style>
.jdl4ogbxa {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m24 18.077l7.399 5.376l-2.826 8.698h-9.146l-2.826-8.698zm-18.5 1.77l11.101 3.606m-4.035 18.14l6.861-9.442m16.006 9.441l-6.86-9.44m13.926-12.305l-11.1 3.606m-7.4-17.045v11.67");
}

.oxhi9fe-c {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m24 6.408l18.5 13.439l-7.066 21.745H12.567L5.5 19.847z");
}

</style>
