<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ig0dfsiwf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:users-plus-corner-fill-sharp" /></template>
<style>
.ig0dfsiwf {
  fill: currentColor;
  d: path("M4 7a5 5 0 1 1 10.001.001A5 5 0 0 1 4 7m12.946-4.607A5 5 0 0 1 15 12a1 1 0 0 1 0-2a3 3 0 1 0 0-6a1 1 0 0 1 0-2a4.9 4.9 0 0 1 1.946.393M19 15v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0m-6.653 7H3a1 1 0 0 1-1-1a6.9 6.9 0 0 1 .895-3.425a6.9 6.9 0 0 1 2.457-2.549a6.9 6.9 0 0 1 3.393-1.021a6.9 6.9 0 0 1 3.459.769a1 1 0 0 1 .355 1.473a3.004 3.004 0 0 0 .45 4.004a.996.996 0 0 1 .087 1.411a1 1 0 0 1-.749.338");
}

</style>
